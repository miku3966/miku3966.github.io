---
title: "51串口通讯"
published: 2024-07-26
description: "介绍串口是一种应用十分广泛的通讯接口，串口成本低、容易使用、通信线路简单，可实现两个设备的互相通信。单片机的串口可以使单片机与单片机、单片机与电脑、单片机与各式各样的模块互相通信，极大的扩展了单片机的应用范围，增强了单片机系统的硬件实..."
image: "https://s2.loli.net/2024/07/28/iKaFzH2fU1eP63Q.jpg"
tags: ["单片机", "51单片机"]
category: "51单片机"
draft: false
---

### 介绍

串口是一种应用十分广泛的通讯接口，串口成本低、容易使用、通信线路简单，可实现两个设备的互相通信。单片机的串口可以使单片机与单片机、单片机与电脑、单片机与各式各样的模块互相通信，极大的扩展了单片机的应用范围，增强了单片机系统的硬件实力。51单片机内部自带**UART** **（Universal Asynchronous Receiver Transmitter** **，通用异步收发器）** ，可实现单片机的串口通信。

STC89C52系列单片机串行口对应的硬件部分对应的管脚是P3.0(RxD)/P3.1(TxD)。

**TXD与RXD要交叉连接**

![](https://s2.loli.net/2024/07/26/EUYfNPVWCxeKHZB.png)

![](https://s2.loli.net/2024/07/26/fMXp9uOYbQ8BmNd.png)

![](https://s2.loli.net/2024/07/26/W3dTMH7mhzCJ5lP.png)

![](https://s2.loli.net/2024/07/26/afoBnVtO79WREu1.png)

**SM0、SM1选择工作方式**

**REN允许串行接受位**

**TI、RI收发中断标志位，必须软件清0**

**收发数据都放在SBUF(串行口数据缓冲器寄存器)上，SBUF事实上是两个缓冲器，共用一个地址。将数据写到SBUF上就是发送，将数据从SBUF读出就是接收**

### 模板

```cpp
//串口初始化
void UART_Init()
{
	SCON=0x50;
	PCON |= 0x80;
	TMOD &= 0x0F;		//设置定时器模式
	TMOD |= 0x20;		//设置定时器模式
	TL1 = 0xF3;		//设定定时初值
	TH1 = 0xF3;		//设定定时器重装值
	ET1 = 0;		//禁止定时器1中断
	TR1 = 1;		//启动定时器1
	EA=1;
	ES=1;
}
//串口发送一个字节数据
void UART_SendByte(unsigned char Byte)
{
	SBUF=Byte;
	while(TI==0);
	TI=0;
}

//串口中断函数
void UART_Routine() interrupt 4
{
	if(RI==1)//如果接收标志位为1，接收到了数据
	{
		P2=SBUF;//将读到的数据输出到P2口
		RI=0;//接收标志位清0
	}
}
```

​
