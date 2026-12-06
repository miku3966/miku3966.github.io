---
title: "免隧道、不断连：我为官方 Antigravity Remote 写了一个 Android 保活客户端"
published: 2026-12-06
description: "保留官方 Antigravity Remote 零部署、免隧道的简单体验，通过 Android 前台服务、WebView 视图层与 Blink DocumentStart 注入，解决切后台断连、原生通知缺失、耗电控制与真机兼容问题。"
tags: ["Android", "Antigravity", "WebView", "WebRTC", "开源项目"]
category: "Android"
draft: false
---

想在外面用手机远程指挥家里的 Antigravity 干活，最省心的路子本来就是用官方的 Remote Control（`antigravity.google.com`）。不用在家里电脑装内网穿透、不用配 Tailscale 或 FRP 隧道，也不用折腾自建中转服务，打开网页登录 Google 账号就能直接连上。

问题在于，这套体验在 Android 手机浏览器里撑不过十分钟。你切出去回条微信，或者把手机息屏放进兜里等 AI 跑完代码，回来一看 WebRTC 会话已经断了。更头疼的是，AI 跑完任务或者需要你点确认时，手机不会弹出任何系统通知。

所以我写了一个轻量级的开源 Android 客户端 **Antigravity Remote**（[GitHub 仓库](https://github.com/miku3966/antigravity-remote-android)）。核心目标只有一个：保留官方远程“家里零部署、免隧道”的简单体验，你只需要在手机上装这一个 App，就能稳定不断连地远程使用家里的 Antigravity，并且收到原生系统通知。

原本以为这只是个 50 行代码套个 WebView 的活，结果一路迭代到 `v1.0.8`，踩遍了 WebRTC 生命周期、跨源 iframe、国产 ROM 后台查杀，甚至还有“跳广告神器”把会话踢进死循环的邪门 Bug。下面把这套方案的设计取舍和踩坑过程完整拆开讲。

---

## 为什么不搭隧道，而是给官方远程做 Android 客户端

在动手写 App 之前，最容易想到的远程方案无非几种：家里装 Tailscale / Cloudflare Tunnel 配 Web 或 SSH，或者直接上 RustDesk / Moonlight 远程桌面。

这些方案都成立，但都有一个共同的维护成本：你得在家里电脑额外常驻一套隧道或远控服务，遇到网络波动、端口策略或屏幕分辨率适配还得折腾。

Antigravity 官方的 Remote Control 已经通过 WebRTC 把穿透和鉴权都做完了，浏览器里打开 `antigravity.google.com` 就能用。真正卡脖子的不是“怎么连回家”，而是**移动浏览器根本不是为长连接后台常驻设计的**。

顺着这个思路，最优解不是再造一套隧道，而是做一个纯粹的本地 WebView 壳：直连官方地址，不包含任何中转服务器或统计 SDK，只专注解决 Android 上的**断连、通知和耗电**三个问题。

---

## 为什么切个微信就会断连：问题不只在 Android 杀后台

一开始我也以为断连纯粹是国产系统（小米 HyperOS / MIUI、ColorOS、HarmonyOS 等）在后台把浏览器冻结了。抓完日志才发现，断连其实是前端和系统两头夹击的结果。

一方面，Android 在用户切应用或息屏时，会向 WebView 派发 `View.GONE` / `View.INVISIBLE`，Chromium 渲染器随之降级甚至暂停定时器。

另一方面，Antigravity 网页端自己也在主动断连。它的 `RemoteControlComponent`（`m_PGmR6b.js`）里会检查 `document.visibilityState === "hidden"`，跨源的界面 iframe（`antigravity.static.usercontent.goog` 下的 `guest_main.js`）同样依赖页面可见性状态。一旦检测到标签页不可见，前端就会主动关闭 WebRTC 的 `mesh-dc` DataChannel，日志里直接报 `User Initiated Abort: Close called`。

这意味着，**只挂一个 Android 前台服务是没用的**。你必须同时在系统层、WebView 视图层和 Blink JS 引擎层一起处理，整体链路如下：

![Antigravity Remote 整体保活与通知链路](/images/antigravity-remote-architecture.svg)

---

## 既要骗过页面不断连，又不能把任务通知骗没了

为了让 WebRTC 连接在切后台和息屏期间保持活跃，我先做了两层拦截：

1. **WebView 原生层（`KeepAliveWebView.kt`）**：保活开启时，将渲染器优先级设为 `RENDERER_PRIORITY_IMPORTANT`（且 `waivedWhenNotVisible = false`），防止切后台后渲染进程被系统降级；同时重写 `dispatchWindowVisibilityChanged`、`onWindowVisibilityChanged` 和 `onVisibilityAggregated`，在保活期间强制上报 `View.VISIBLE`。`MainActivity` 在 `onPause()` / `onStop()` 里也绝不调用 `webView.onPause()` 和 `pauseTimers()`。
2. **Blink 引擎层（`KeepAliveJs.kt`）**：通过 `WebViewCompat.addDocumentStartJavaScript(this, KeepAliveJs.DOCUMENT_START_SCRIPT, setOf("*"))` 在页面任何脚本执行前注入逻辑。用 `DocumentStart` 而不是 `onPageFinished` 注入有两个原因：一是能穿透严格的 CSP，二是 `setOf("*")` 会自动覆盖跨源子 iframe。脚本会把 `document.visibilityState` 固定为 `'visible'`、`document.hidden` 固定为 `false`，并在捕获阶段拦截 `visibilitychange`、`pagehide`、`freeze` 和 `blur`。

做到这一步，切微信和息屏确实不断连了，但到 `v1.0.6` 接系统通知时，我踩进了整个项目最有意思的一个坑。

Android WebView 原生是没有 `window.Notification` API 的，所以我在 `DocumentStart` 里给网页补齐了 `window.Notification` 构造函数，并 hook 了 `ServiceWorkerRegistration.prototype.showNotification`，通过 `AgKeepAliveBridge` 转发给 `WebNotificationHelper` 弹出 Android 高优先级系统通知。

桥接代码写完一测，后台居然一条通知都没弹。排查下来发现，Antigravity 的跨源界面里判断“用户当前是不是正在看页面”的条件是：

```javascript
document.visibilityState !== "hidden" && document.hasFocus()
```

因为我之前把 `visibilityState` 和 `hasFocus()` 一起伪装成了前台状态，网页以为我正死盯着屏幕，于是把所有任务完成通知全静默吞掉了。

最终在 `v1.0.7` 里的解法其实非常干净，把两个状态拆开报：

```javascript
Object.defineProperty(Document.prototype, 'visibilityState', {
    configurable: true,
    get: function() {
        return (isKeepAliveActive() || !isInBackground()) ? 'visible' : 'hidden';
    }
});

var origHasFocus = Document.prototype.hasFocus;
Document.prototype.hasFocus = function() {
    if (isKeepAliveActive()) return !isInBackground();
    return origHasFocus ? origHasFocus.call(this) : !isInBackground();
};
```

保活期间，`visibilityState` 继续维持 `'visible'` 稳住 WebRTC，`hasFocus()` 则通过原生桥接如实返回 `!isInBackground()`。这样一来，只要你切去别的 App 或息屏，网页既不会断开连接，又能在任务完成或需要审批时立刻触发原生系统通知，点击通知直接回到当前会话。

---

## 我砍掉了“静音音频保活”：怎么做克制的后台常驻

聊到 Android 后台保活，很多人第一反应是播一段无声音频，或者常驻 `PARTIAL_WAKE_LOCK` 死扛。早期版本我也试过静音音频方案，结果非常难受：它会抢占系统媒体焦点，你切出去听歌、刷视频或者听播客，声音会被直接打断，体验很流氓。

在 `v1.0.3` 里我彻底删掉了静音音频，改成了纯粹的 Android 14 `FOREGROUND_SERVICE_SPECIAL_USE` 前台服务（`KeepAliveService.kt`）。同时为了不让手机在兜里变成暖手宝，在 `v1.0.4` 之后补了四项省电约束：

1. **后台 `requestAnimationFrame` 节流到 1fps**：页面在后台依然被“骗”成可见状态，如果前端有动画或高频重绘循环，会白烧 CPU 和 GPU。我们在 `KeepAliveJs.kt` 里包了一层 `requestAnimationFrame`，当处于保活后台态时，改用 `setTimeout(..., 1000)` 降频到 1fps，并用负数 ID 维护回调表，保证 `cancelAnimationFrame` 依然正常工作，同时不影响 WebRTC 的心跳定时器。
2. **仅在 Wi-Fi 下按需持有 `WifiLock`**：通过 `ConnectivityManager.NetworkCallback` 实时监听网络类型，只有当前活跃网络包含 `TRANSPORT_WIFI` 时才申请 `WIFI_MODE_FULL_LOW_LATENCY`，切到蜂窝流量立刻释放，避免额外耗电。所有 CPU 锁（4 小时超时、每 3 小时自动续期）和 Wi-Fi 锁的申请释放都包在 `WakeLockCompat.kt` 里做 fail-soft 容错，防止部分国产 OEM 权限管家回收安装期权限导致崩溃。
3. **20 分钟无交互自动退避**：`MainActivity` 在 `dispatchTouchEvent` 和 `dispatchKeyEvent` 里记录用户操作（经过 `IdleKeepAlivePolicy` 30 秒防抖，避免频繁跨组件发 Intent）。如果连续 20 分钟没有任何交互，服务会自动释放全部硬件锁并退出前台服务，退回普通网页的低功耗待机状态；等你下次切回 App，再自动恢复保活。
4. **1200ms 优雅关闭宽限期**：这是很容易忽略的细节。当 20 分钟超时或用户在通知栏点“暂停保活”时，不能直接调用 `webView.onPause()` 和 `pauseTimers()` 把 JS 线程冻死，否则网页来不及清理 WebRTC 连接和 `chromium:PowerSaveBlocker`。我们的做法是先调用 `notifyJsPowerState(false, true)`，通过 `postMessage` 递归通知主框架和跨源 iframe 派发真实的 `visibilitychange`、`pagehide` 和 `blur` 事件，等待 **1200ms** 让网页优雅断开连接，再冻结 WebView：

```kotlin
val pauseTask = Runnable {
    pendingPauseRunnable = null
    if (!isActivityResumed && !KeepAliveService.isKeepAliveEnabled) {
        webView.onPause()
        webView.pauseTimers()
    }
}
pendingPauseRunnable = pauseTask
mainHandler.postDelayed(pauseTask, 1200L)
```

交互上我也刻意做了减法：App 内部**不画任何悬浮球、不加多余顶栏**，保持完整全屏。三个控制入口（暂停/恢复保活、刷新网页、彻底退出）全部收纳在下拉通知栏的常驻通知里。点“彻底退出”会直接释放所有锁、销毁 WebView、移除最近任务卡片并结束进程，做到零后台残留。

---

## 三个只在真实 Android 机上才会撞见的邪门问题

核心保活跑通之后，真机日常使用里又冒出了三个完全意料之外的坑，每一个都花了不少时间排查：

### 1. “跳广告”无障碍工具 + `<base href="/">` 引发的会话循环重载

有一次在真机上测试，会话莫名其妙每隔几秒就自动跳回首页重载。盯了半天 DOM 和跳转日志才破案：Antigravity 网页顶部有一个给屏幕阅读器用的隐藏锚点 `a.skip-to-content-link`（文本类似 "Skip to main content"，`href="#main-content"`）。

手机上装了李跳跳 / GKD 这类自动跳过开屏广告的无障碍服务后，它们扫描到带 “Skip” 字样的节点，直接模拟点击了它。偏偏页面里声明了 `<base href="/">`，于是 `#main-content` 被解析成了根路径 `/#main-content`，直接把当前正在进行的 `/r/<uuid>` 远程会话踢回首页，进入死循环。

解法在 `KeepAliveJs.kt` 里做了四重防护：注入 `display: none !important` 样式、把节点标上 `aria-hidden="true"` / `tabindex="-1"` / `inert = true`、在文档捕获阶段拦截点击事件，并用 `MutationObserver` 盯住动态挂载的节点。为了防止长对话流式输出时 `MutationObserver` 拖慢渲染性能，节点处理完或页面 `load` 15 秒后会自动 `disconnect()`，只保留零开销的 CSS 和点击拦截。

### 2. 旧版 Android System WebView 登录后白屏卡死

部分国产手机系统自带的 WebView 内核版本偏旧（Chromium < 128），登录完 Google 账号跳进 `/remote` 或 `guest.html` iframe 时会直接白屏卡死。抓取 Console 报错，发现前端打包产物用到了较新的标准 API。

我们在 `DocumentStart` 阶段提前注入了 6 个轻量垫片：`AbortSignal.any`、`Promise.withResolvers`、`Promise.try`、`URL.canParse`、`Array.prototype.findLast` 和 `Array.prototype.findLastIndex`，老内核机型瞬间恢复正常。

### 3. Google OAuth 的 `403 disallowed_useragent`

Google 登录页会检测 User-Agent 里的 WebView 标记，直接拒绝登录并抛 `403 disallowed_useragent`。

我们在 `KeepAliveWebView.kt` 里把默认 UA 中的 `; wv` 和 `Version/x.x` 剥离掉，伪装成标准 Chrome Mobile，同时在 `WebChromeClient.onCreateWindow` 里用全屏 `Dialog` 承载 OAuth 弹窗，并在页面加载结束与生命周期切换时主动调用 `CookieManager.getInstance().flush()` 落盘，确保登录态不会因为进程被回收而丢失。

---

## 这套方案的边界与已知局限

把话说在前面，这个 App 不是万能的，有三个客观边界需要知道：

- **绕不过国产 ROM 的系统级强杀**：如果系统省电策略是默认的“智能限制”，HyperOS / ColorOS / HarmonyOS 依然可能在息屏一段时间后强杀进程。首次使用仍需要手动把本应用（以及你正在使用的网络代理工具）的省电策略设为“无限制”。
- **依赖官方网页当前的可见性逻辑**：保活和通知触发依赖官方前端目前的 `visibilityState` 与 `hasFocus()` 判断方式，如果 Google 未来重构远程页面的断连机制，注入脚本需要跟着适配。
- **不适合长时间忘在后台挂机**：超过 20 分钟没有任何屏幕触摸或按键交互，保活会自动停止以保护续航；如果你需要通宵挂机不看手机，它并不是为那种场景设计的。

---

## 下载与自行编译

项目以 MIT 协议完整开源，纯本地直连 `https://antigravity.google.com`，没有任何第三方统计或中转服务，源码只有 7 个 Kotlin 文件，可以直接审计：

- **源码仓库**：[github.com/miku3966/antigravity-remote-android](https://github.com/miku3966/antigravity-remote-android)
- **直接下载 APK**：前往 [GitHub Releases](https://github.com/miku3966/antigravity-remote-android/releases/latest) 安装最新版本的 `AntigravityRemote-v*.apk`（支持 Android 8.0 / API 26 及以上，后续版本由同一持久化签名通过 GitHub Actions 构建，可直接覆盖升级）。

如果你更放心自己编译，本地备好 JDK 17 和 Android SDK（API 34）即可：

```bash
./gradlew testDebugUnitTest --no-daemon
./gradlew assembleRelease --no-daemon
```

装好后在手机上允许通知与忽略电池优化，登录自己的 Google 账号，就可以不用折腾任何隧道，直接稳定连回家里的 Antigravity 了。如果在你手头的机型或系统上遇到了新的兼容问题，欢迎直接提 Issue。
