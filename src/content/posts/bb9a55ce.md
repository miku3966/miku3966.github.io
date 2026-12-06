---
title: "51点灯闪烁（汇编+c语言）"
published: 2024-07-23
updated: 2024-07-25
description: "时钟周期、机器周期、指令周期与指令时序时钟周期：时钟周期是单片机时钟控制信号的基本时间单位。若晶振的震荡频率为f，则时钟周期为T=1/f。如一块单片机晶振为f=6MHz,T=166.7ns。 机器周期：CPU完成一个基本操作所需要的时..."
image: "https://s2.loli.net/2024/07/28/LzOm2YkdMINJnAB.png"
tags: ["单片机", "51单片机"]
category: "51单片机"
draft: false
---

## 时钟周期、机器周期、指令周期与指令时序

时钟周期：时钟周期是单片机时钟控制信号的基本时间单位。若晶振的震荡频率为f，则时钟周期为T=1/f。如一块单片机晶振为f=6MHz,T=166.7ns。

机器周期：CPU完成一个基本操作所需要的时间称为机器周期。AT89C51/52的12个时钟周期为一个机器周期。T=12/f。若f=12MHZ,T=1us。

指令周期：执行一条指令所需的时间，一般为1~4个机器周期。

## 仿真

由于本人的51单片机不在身边本实验通过仿真来实现。

![](https://s2.loli.net/2024/07/25/MsIbCcVrHnmtJBE.png)

## 汇编代码

```
ORG 0000H
LJMP START
ORG 0040H
	
START:SETB P0.0;熄灭p0.0的灯
	  LCALL DELAY;进入延时
	  CLR P0.0;点亮p0.0
	  LCALL DELAY;延时
	  AJMP START;跳转回START循环闪烁
DELAY:MOV R7,#250;250*250=62500，62500*2=125000us=125ms
D1:	  MOV R6,#250
D2:	  DJNZ R6,D2;R6减一如果不等于0则跳转到D2,原地执行250次
	  DJNZ R7,D1;R7减一如果不等于0则跳转到D1
	  RET;子程序返回指令
END
```

延时时间的计算：DJNZ指令是双周期指令，执行一次需要两个指令周期，250*250=62500，62500*2=125000us=125ms

## C语言代码

```cpp
#include <REGX52.H>
void delay_ms(unsigned int ms)//ms延时函数
{
	unsigned int i,j;
	for(i=ms;i>0;i--)
		for(j=110;j>0;j--);
}

void main()
{
	while(1)
	{
		P0_1=1;
		delay_ms(500);
		P0_1=0;
		delay_ms(500);
	}
}
```

​
