---
title: "零基础入门：西门子博途 V21 + S7-PLCSIM Advanced V8.0 + Factory IO 2.5.10 联合仿真全流程"
published: 2026-12-07
description: "手把手带你用 TIA Portal V21 组态 S7-1500 PLC、配置无密码安全与 PUT/GET 通信、编写经典起保停梯形图，通过 S7-PLCSIM Advanced V8.0 打通 TCP/IP 虚拟网卡，并与 Factory IO 2.5.10 完成 3D 传送带联合仿真。"
tags: ["西门子", "TIA Portal", "S7-1500", "PLCSIM Advanced", "Factory IO", "PLC仿真"]
category: "工控自动化"
draft: false
---

没有实体 PLC 硬件也能学西门子工控编程？完全可以。相比只能做基础本地逻辑测试的普通版 `S7-PLCSIM`，**`SIMATIC S7-PLCSIM Advanced V8.0`** 能通过虚拟以太网适配器模拟真实的 **S7-1500** 控制器，不仅支持完整的博途在线调试，还能直接和 Factory IO、HMI、上位机或 OPC UA 客户端进行 TCP/IP 通信。

本文以 **TIA Portal V21** + **S7-PLCSIM Advanced V8.0** 为环境，从新建项目、添加 S7-1500 CPU、打通虚拟网卡通信与安全向导配置，到编写经典的「起保停」自锁梯形图并下载在线监控，完整走一遍入门全流程。

---

## 一、环境准备与核心概念

在开始前，确保电脑已安装以下两套西门子软件：

1. **TIA Portal V21（博途）**：负责 PLC 硬件组态、网络与安全配置、编写梯形图并编译下载。
2. **S7-PLCSIM Advanced V8.0**：负责在电脑上虚拟出一台带独立 IP 的 S7-1500 PLC 实例。

> [!TIP]
> **为什么选 `S7-PLCSIM Advanced` 而不是普通 `S7-PLCSIM`？**
> 普通版 `S7-PLCSIM` 走内部软总线（Softbus），外部软件（如 Factory IO、第三方上位机）无法直接通过标准 TCP/IP 访问；而 `S7-PLCSIM Advanced V8.0` 安装时会在 Windows 中注册一块 **`Siemens PLCSIM Virtual Ethernet Adapter`** 虚拟网卡，让虚拟 PLC 拥有真实的局域网 IP（例如 `192.168.0.1`），通信体验几乎等同于真机。

---

## 二、新建博途项目并添加 S7-1500 CPU

### 1. 启动博途并创建项目

打开 **TIA Portal V21** 后，首先进入的是 **Portal 视图**。

![博途 V21 启动界面](./tia-plcsim-tutorial/01-portal-start.png)

在左侧选择 **创建新项目**，填写项目名称（例如 `TIA_PLCSIM_Demo`）与保存路径后点击 **创建**：

![创建新项目](./tia-plcsim-tutorial/02-create-project.png)

项目创建完成后会进入「新手上路」向导页，点击左下角的 **项目视图** 即可切换到工程师最常用的经典多窗口开发界面：

![项目创建完成](./tia-plcsim-tutorial/03-project-created.png)

### 2. 添加 S7-1500 控制器

在项目视图左侧的 **项目树** 中双击 **添加新设备**，在弹出的硬件目录中选择：
- 设备类型：**控制器**
- 系列：**SIMATIC S7-1500** → **CPU** → **CPU 1511-1 PN**
- 订货号与固件版本（**教学仿真与 Factory IO 联调推荐**）：优先选 **`6ES7 511-1AK02-0AB0`（固件 `V2.9`）**，可直接全程无密码并兼容传统 PUT/GET 通信；若按默认选了最新 **`6ES7 511-1AL03-0AB0`（固件 `V4.1`）**，后续接入 Factory IO 前按第八章通过「更改设备」切回 `V2.9` 即可。

![添加 S7-1500 CPU 1511-1 PN](./tia-plcsim-tutorial/04-add-s7-1500.png)

点击 **确定** 后，博途 V21 会自动弹出 **PLC 安全设置** 向导。

---

## 三、关键配置：安全向导、仿真支持与 IP 通信

很多新手在用 S7-1500 做仿真时卡在「无法连接」、「密码错误」或「禁止编译下载」，问题基本都出在下面这 4 处配置。

### 1. 配置 PLC 安全设置向导（教学仿真统一建议：无密码 + 关闭安全通信限制）

在 **PLC 安全设置** 向导中，不同场景的选择建议如下：
- **本地教学仿真 / 联调 Factory IO（推荐）**：直接**取消密码保护与访问限制**，省去反复输入密码与 UMAC 鉴权拦截。
- **真实产线部署**：再按安全规范开启机密组态密码、安全通信与用户角色控制。

具体在向导中按以下 3 步勾选即可：

1. **保护机密的 PLC 数据**：**取消勾选**「保护机密的 PLC 组态数据」（无需设置密码）。若你新建时选的是 `V4.1` 固件且界面强制要求密码，建议直接将设备改为 `V2.9` 固件即可彻底免密码。

![PLC 安全设置向导首页](./tia-plcsim-tutorial/05-plc-security-wizard.png)

2. **PG/PC 和 HMI 的通信模式**：取消勾选「仅支持 PG/PC 和 HMI 安全通信」，使其兼容传统 S7 通信（对接 Factory IO 必需）。
3. **PLC 访问保护**：选择 **完全访问权限（无任何保护）**（或旧向导中的 **禁用访问控制**），点击 **完成** 并在弹窗确认。

![禁用访问控制](./tia-plcsim-tutorial/06-plc-security-access.png)

向导完成后，博途会自动进入 `PLC_1 [CPU 1511-1 PN]` 的 **设备视图**：

![PLC_1 设备视图](./tia-plcsim-tutorial/07-device-view.png)

### 2. 启用「支持在块编译过程中进行仿真」

这一步是 **PLCSIM / PLCSIM Advanced 仿真的必备开关**，否则编译后的块无法下载到虚拟 PLC 中：

1. 在左侧项目树最顶部右键点击项目名称 `TIA_PLCSIM_Demo` → **属性**（快捷键 `Alt + Enter`）。
2. 切换到 **保护** 标签页，勾选 **支持在块编译过程中进行仿真**，点击 **确定**。

![启用块编译仿真支持](./tia-plcsim-tutorial/08-project-protection.png)

### 3. 确认 PROFINET 接口 IP 地址

在设备视图中单击 `PLC_1` 底部的绿色 PROFINET 网口，在下方 **属性 → 常规 → 以太网地址** 中确认 CPU 的 IP 地址：

- **IP 地址**：`192.168.0.1`
- **子网掩码**：`255.255.255.0`

![确认 PLC 以太网 IP 地址](./tia-plcsim-tutorial/08b-plc-ip-config.png)

> [!IMPORTANT]
> **Windows 虚拟网卡同网段检查**：确保 Windows 网络适配器中的 **`Siemens PLCSIM Virtual Ethernet Adapter`** 也处于同一网段（例如本机为 `192.168.0.77 / 255.255.255.0`），否则博途或外部仿真软件无法通过 TCP/IP 找到 `192.168.0.1`。

### 4. Windows 侧：设置 PG/PC 接口（Set PG/PC Interface）

在启动虚拟 PLC 和下载程序之前，还必须在 Windows 系统中完成一项**系统级一次性设置**——配置 **PG/PC 接口**（装好博途和 PLCSIM Advanced 后配一次即可，后续新建项目不需要每次重配）：

1. **打开入口**（任选其一）：
   - 打开 Windows **控制面板**（查看方式切到「大图标」或「小图标」），找到 **设置 PG/PC 接口（32 位）** 或 **设置 PG/PC 接口（64 位）**。
   - 也可以直接在 TIA Portal 顶部菜单栏点击 **选项 → 设置 PG/PC 接口** 打开。
2. **管理员权限提示**：如果是全新安装的系统，建议**右键「以管理员身份运行」**打开一次，确认对应的虚拟网卡接口处于已启用状态，避免配置无法写入或接口列表缺失。
3. **关键参数配置**：
   - **应用程序访问点**：选择 **`S7ONLINE (STEP 7)`**。
   - **为使用的接口分配参数**：在列表中选择 **`Siemens PLCSIM Virtual Ethernet Adapter`** 对应的 TCP/IP 项（通常显示为 `Siemens PLCSIM Virtual Ethernet Adapter.TCPIP.1`），点击 **确定** 保存。
   - **同网段确认**：同时确认 Windows 网络适配器中该虚拟网卡的 IPv4 地址与 PLC 处于同一网段（`192.168.0.x / 255.255.255.0`，且不与 PLC 的 `192.168.0.1` 冲突）。
4. **未配置时的典型现象**：如果漏掉这一步或选错了物理网卡，后续常见报错包括：博途/PLCSIM 搜索不到兼容设备、点击下载失败或卡在在线访问、以及 Factory IO 连接虚拟 PLC 失败或超时。

> [!NOTE]
> **作者环境说明**：本文实操所用的本机此前已经配置过 PG/PC 接口，因此整套流程（包括让 AI 全自动操作）都没有触发该问题。如果你是在**全新系统或刚装完软件的电脑**上跟着操作，请务必先补完这一步，否则后面的下载和 3D 联合仿真都会卡住。

---

## 四、启动 S7-PLCSIM Advanced V8.0 虚拟 PLC

打开 **S7-PLCSIM Advanced V8.0** 控制面板：

![S7-PLCSIM Advanced V8.0 初始界面](./tia-plcsim-tutorial/09-plcsim-adv-v8.png)

按以下步骤创建并启动虚拟实例：

1. **Online Access** 选择 **`TCP/IP Single Adapter`**（确认下方显示 `TCP/IP communication with: <Local>`，走虚拟以太网适配器以支持完整网络通信）。
2. 展开 **Start Simulated PLC Instance**：
   - **Instance name**：建议直接填 `factoryio`（也可以填 `PLC_1` 等任意名称；本文前半段基础调试截图使用 `PLC_1`，第八章切换 V2.9 固件联调时新建了名为 `factoryio` 的干净实例，两者只要 IP 均为 `192.168.0.1` 效果完全一致）。
   - **IP address [X1]**：`192.168.0.1`
   - **Subnet mask**：`255.255.255.0`
   - **PLC family**：保持 `S7-1500`
3. 点击 **Start**。

几秒钟后，下方 **Active PLC Instance(s)** 列表中会出现对应的虚拟 PLC 实例（下图为 `PLC_1 / 192.168.0.1`），左侧状态灯呈黄色（STOP 状态，等待下载程序）：

![PLCSIM Advanced V8.0 实例已创建](./tia-plcsim-tutorial/09-plcsim-adv-v8-running.png)

---

## 五、编写「起保停」自锁梯形图

回到博途项目视图，在左侧项目树依次展开 **`PLC_1` → `程序块` → 双击 `Main [OB1]`**，打开主程序梯形图编辑器。

我们编写工控领域最经典的 **起保停（自锁）控制电路**：
- `%M0.0`（常开触点）：启动信号（按下接通）
- `%M0.1`（常闭触点）：停止信号（按下断开）
- `%Q0.0`（输出线圈 + 并联常开自锁触点）：电机/运行指示灯

最终梯形图如下：

```
  %M0.0        %M0.1              %Q0.0
---| |---+------|/|----------------( )---
         |
  %Q0.0  |
---| |---+
```

![Main OB1 起保停梯形图](./tia-plcsim-tutorial/10-ob1-ladder-logic.png)

按 `Ctrl + S` 保存项目，再选中 `PLC_1` 按 `Ctrl + B` 编译，确认底部信息栏显示 **错误：0**。

---

## 六、下载程序到虚拟 PLC 并运行

1. 选中项目树中的 `PLC_1 [CPU 1511-1 PN]`，按 `Ctrl + L`（或点击工具栏的 **下载到设备** 按钮）。
2. 博途通过虚拟网卡自动发现 `192.168.0.1` 后，会弹出证书信任提示，点击 **连接** 信任该虚拟 PLC 的自签名证书：

![信任虚拟 PLC 证书](./tia-plcsim-tutorial/11-extended-download.png)

3. 进入 **加载预览** 窗口，确认目标为 `PLC_1` 且提示「已就绪，可进行加载」，点击 **装载**：

![加载预览](./tia-plcsim-tutorial/12-load-preview.png)

4. 下载完成后在 **加载结果** 窗口看到「下载到设备已顺利完成」，点击 **完成**：

![加载结果](./tia-plcsim-tutorial/13-load-results.png)

5. 回到 **S7-PLCSIM Advanced V8.0** 控制面板，选中 `PLC_1` 实例，点击工具栏左上角的绿色 **RUN** 按钮，虚拟 PLC 的指示灯由黄转绿，正式进入运行状态：

![PLCSIM Advanced V8.0 进入 RUN 状态](./tia-plcsim-tutorial/14-plcsim-adv-run.png)

---

## 七、在线监控与自锁逻辑验证

回到博途 `Main [OB1]` 编辑器，点击右上工具栏的 **启用/禁用监控（小眼镜图标）**。

当顶部标题栏变为橙色、底部提示 **`已通过地址 IP=192.168.0.1 连接到 PLC_1`** 时，即表示在线监控已生效。初始状态下，绿色能流停在 `%M0.0` 和 `%Q0.0` 左侧：

![OB1 在线监控初始状态](./tia-plcsim-tutorial/15-online-monitor-idle.png)

接下来验证自锁逻辑：
1. 选中 `%M0.0`（或通过右击 → 修改 → **修改为 1**，快捷键 `Ctrl + F2`），模拟按下启动按钮，`%Q0.0` 线圈立即得电变绿。
2. 再次将 `%M0.0` **修改为 0**（快捷键 `Ctrl + F3`），模拟松开启动按钮。可以看到，尽管上方 `%M0.0` 支路已断开（蓝色虚线），但下方并联的 **`%Q0.0` 自锁触点保持接通（绿色实线）**，`%Q0.0` 线圈持续输出：

![OB1 在线监控自锁保持状态](./tia-plcsim-tutorial/16-online-monitor-latched.png)

3. 若要停止输出，只需将常闭触点 `%M0.1` 修改为 `1`（断开能流），`%Q0.0` 即刻失电复位，之后再将 `%M0.1` 恢复为 `0` 即可。

---

## 八、接入 Factory IO 2.5.10 实现 3D 联合仿真

只看博途里的绿色能流还不够直观，接下来我们把虚拟 S7-1500 接入 **Factory IO 2.5.10**，用刚才写的 `%Q0.0` 自锁程序直接驱动 3D 工厂里的滚筒传送带。

### 1. 博途侧关键准备：确认固件 V2.9 + 无密码 + 开启 PUT/GET

Factory IO 的 `Siemens S7-1200/1500` 驱动底层通过传统 **S7 PUT/GET（ISO-on-TCP 102 端口）** 读写 `%I` / `%Q` 映像区。如果前面已经直接选用 **V2.9** 并按第三章取消了密码保护，这里只需确认开启 PUT/GET；若前面选了默认的 **V4.1** 固件，按以下两步切回即可：

1. 在设备视图中右键 `PLC_1` → **更改设备**，切换为 **固件 V2.9**（`6ES7 511-1AK02-0AB0`）。
2. 打开 `PLC_1` **属性 → 常规 → 防护与安全**，核对以下 4 项：
   - **保护 PLC 组态数据**：取消勾选 **保护机密的 PLC 组态数据**（无需密码）。
   - **访问控制**：选择 **完全访问权限（无任何保护）**。
   - **连接机制 → 与 TIA Portal 和 HMI 的通信模式**：取消勾选 **仅支持 PG/PC 和 HMI 安全通信**。
   - **连接机制 → 允许来自远程对象的 PUT/GET 通信访问**：勾选 **允许来自远程对象的 PUT/GET 通信访问**。

![开启远程 PUT/GET 通信访问](./tia-plcsim-tutorial/20b-tia-put-get.png)

3. 按 `Ctrl + S` 保存项目。为避免旧固件虚拟存储卡残留配置干扰，建议在 S7-PLCSIM Advanced V8.0 中新建一个干净的实例（例如命名为 `factoryio`，`Online Access` 选中 `TCP/IP Single Adapter` 且下方显示 `TCP/IP communication with: <Local>`，`IP` 为 `192.168.0.1`），再重新编译下载并切换到绿色 `RUN` 状态。

> [!TIP]
> **快速验证虚拟网卡是否真正打通**：在 Windows 终端执行 `ping -n 2 -S 192.168.0.77 192.168.0.1`（`192.168.0.77` 为本机 `Siemens PLCSIM Virtual Ethernet Adapter` 的 IP）。只要返回 `Reply from 192.168.0.1: bytes=32 time<1ms`，说明虚拟交换机与 PLC TCP/IP 链路完全正常。

### 2. 打开 Factory IO 并加载入门场景

启动 **Factory IO 2.5.10**，在欢迎界面左侧点击 **场景**：

![Factory IO 启动欢迎界面](./tia-plcsim-tutorial/17-factoryio-home.png)

在内置场景列表中选择第一个最经典的入门场景 **`1 - From A to B`**（单条滚筒传送带 + 末端光电传感器）：

![选择 1 - From A to B 场景](./tia-plcsim-tutorial/18-factoryio-scenes.png)

场景加载完成后，可以看到 A 端放置着一个白色料箱，中间是滚筒传送带 **`Conveyor`**，B 端装有光电传感器 **`Sensor`**：

![1 - From A to B 场景已加载](./tia-plcsim-tutorial/19-factoryio-scene-loaded.png)

### 3. 配置 `Siemens S7-1200/1500` 驱动并连接

按快捷键 **`F4`**（或菜单 **文件 → 驱动**）进入驱动配置页面：

1. 在左上角驱动下拉列表中选择 **`Siemens S7-1200/1500`**（注意：对接 S7-PLCSIM Advanced 时走 TCP/IP 通信，不要选旧版的 `Siemens S7-PLCSIM`）。
2. 点击右上角 **配置**，按以下参数填写：
   - **类型**：`S7-1500`
   - **主机**：`192.168.0.1`（与虚拟 PLC IP 一致）
   - **网络适配器**：选择 **`Siemens PLCSIM Virtual Ethernet Adapter`**
   - **I/O 映射**：默认已将 `Sensor` 映射到 `%I0.0`、`Conveyor` 映射到 `%Q0.0`。

![Factory IO S7-1500 驱动配置](./tia-plcsim-tutorial/20-factoryio-driver-config.png)

3. 返回驱动界面，点击右上角 **连接**。当驱动名称右侧亮起**绿色对勾**、右上角按钮变为「断开连接」时，说明 Factory IO 已经成功连上虚拟 S7-1500：

![Factory IO 成功连接虚拟 S7-1500](./tia-plcsim-tutorial/21-factoryio-connected.png)

### 4. 运行 3D 联合仿真

1. 按 `Esc` 返回 3D 场景视图，按 **`F5`**（或点击顶部绿色播放按钮）启动 Factory IO 仿真，此时右下角状态栏显示绿色的 **`Siemens S7-1200/1500`**。
2. 在博途 `Main [OB1]` 在线监控中将 `%M0.0` 置 `1` 再复位为 `0`，触发起保停自锁，虚拟 PLC 输出 **`%Q0.0 = TRUE`**。
3. 切回 Factory IO，可以看到 **`Conveyor`** 滚筒立即转动，白色料箱沿着传送带平稳地从 A 端运往 B 端：

![Factory IO 3D 传送带联合仿真运行中](./tia-plcsim-tutorial/22-factoryio-running.png)

将 **S7-PLCSIM Advanced V8.0** 与 **Factory IO** 同屏对照，可以清晰看到虚拟 PLC（实例 `factoryio / 192.168.0.1`，`TCP/IP Single Adapter` / `<Local>` 绿色 `RUN`）与 3D 产线的实时联动效果：

![PLCSIM Advanced V8.0 与 Factory IO 联合仿真同框](./tia-plcsim-tutorial/23-joint-sim-tia-factoryio.png)

---

## 总结与避坑速查

通过 **TIA Portal V21 + S7-PLCSIM Advanced V8.0 + Factory IO 2.5.10**，我们用纯软件环境完整走通了 S7-1500 PLC 从硬件组态、安全与通信设置、起保停梯形图编程、TCP/IP 下载在线监控到 3D 产线联合仿真的全链路。

最后汇总本次实操中最容易踩坑的 5 个要点，方便排查：

1. **新系统先配 PG/PC 接口**：在控制面板「设置 PG/PC 接口（32 位/64 位）」或博途「选项 → 设置 PG/PC 接口」中，将 `S7ONLINE (STEP 7)` 指向 `Siemens PLCSIM Virtual Ethernet Adapter` 的 TCP/IP 项（如 `.TCPIP.1`），新装系统用管理员权限打开确认一次；未配好会导致搜不到设备、无法下载或 Factory IO 连接超时。
2. **驱动别选错**：对接 `S7-PLCSIM Advanced` 请在 Factory IO 中选择 **`Siemens S7-1200/1500`**（配 `192.168.0.1` + `Siemens PLCSIM Virtual Ethernet Adapter`），选 `Siemens S7-PLCSIM` 容易出现 `Error Code: -4, DoesNotExist`。
3. **固件与安全设置**：本地教学仿真若不想被密码和 UMAC 权限拦截，可将 CPU 1511-1 PN 设为 **V2.9**，取消勾选「保护机密的 PLC 组态数据」和「仅支持 PG/PC 和 HMI 安全通信」，设为「完全访问权限（无任何保护）」并勾选 **PUT/GET**。
4. **虚拟网卡与 `<Local>`**：在 PLCSIM Advanced V8.0 中选 `TCP/IP Single Adapter` 时，确认下方显示 `TCP/IP communication with: <Local>`，且 Windows 中的 `Siemens PLCSIM Virtual Ethernet Adapter` 与 PLC 位于同一子网（如 `192.168.0.x / 255.255.255.0`）。
5. **验证连通性**：若 Factory IO 提示连接失败，先用 `ping -S <虚拟网卡IP> <PLC_IP>` 排查二层/网段是否通畅，再检查 PLC 是否处于绿色 `RUN` 状态以及是否已重新下载开启 PUT/GET 后的硬件组态。
