# 格式化字符串
## 占位符格式 https://zh.wikipedia.org/wiki/%E6%A0%BC%E5%BC%8F%E5%8C%96%E5%AD%97%E7%AC%A6%E4%B8%B2
%[parameter][flags][field width][.precision][length]type

parameter【默认情况占位符从0到n，与参数数量一致，使用parameter可自定义对应顺序】
n$，n是用这个格式说明符（specifier）显示第几个参数；这使得参数可以输出多次，使用多个格式说明符，以不同的顺序输出。 如果任意一个占位符使用了parameter，则其他所有占位符必须也使用parameter。这是[POSIX](https://zh.wikipedia.org/wiki/POSIX)扩展，不属于[ISO C](https://zh.wikipedia.org/wiki/C%E8%AF%AD%E8%A8%80)。
printf("%2$d %2$#x; %1$d %1$#x",16,17) 产生"17 0x11; 16 0x10"

[flags]+
+，空格，-，#，0


field width
输出的最小宽度

.precision
输出的最大长度

length
浮点型/整型参数长度，hh,h,ll,l,L,z,j,t

type



示例
"%2$d %2$#x; %1$d %1$#x\n",16,17
17 0x11; 16 0x10

"%+d\n",16
+16

"%4d\n",16
  16

"%.3d\n",16
016

"%.3f\n",16.0
16.000


## 格式化字符串漏洞原理
占位符可被控制时，攻击者可注入占位符，欺骗函数访问或修改非预期的内存地址

## 漏洞利用
### 程序崩溃
程序访问该程序不可访问的地址时会崩溃，%s%s%s%s%s%s%s%s%s
![image](https://github.com/user-attachments/assets/a45384ba-1b0a-491b-bebd-6254ff80fd41)
### 泄露内存
#### 泄露栈内存
`#include <stdio.h>
int main() {
  char s[100];
  int a = 1, b = 0x22222222, c = -1;
  scanf("%s", s);
  printf("%08x.%08x.%08x.%s\n", a, b, c, s);
  printf(s);
  return 0;
}`
通过修改s的type，可以获取栈中相对s之后的数据【%p,%s,%d,%n$s等】
![image](https://github.com/user-attachments/assets/bc99a08c-9dcc-4e9e-81e2-a4fe8a942779)


#### 泄露任意地址内存
ASLR
在计算机科学中，地址空间配置随机加载（英语：Address space layout randomization，缩写ASLR，又称地址空间配置随机化、地址空间布局随机化）是一种防范内存损坏漏洞被利用的计算机安全技术。[地址在运行前是不确定的]，防御基于内存地址预测的攻击（如缓冲区溢出、ROP攻击）。

GOT表（Global Offset Table，全局偏移表） 是动态链接程序在运行时用于解析和访问全局变量、函数地址的核心机制。它常与 PLT（Procedure Linkage Table，过程链接表） 配合使用，实现 延迟绑定（Lazy Binding）。以下是深入解析：

1. GOT 的作用
动态链接的核心：
在动态链接的 ELF 文件中，外部函数（如 printf）的地址在编译时未知，需在运行时由动态链接器（ld-linux.so）解析。GOT 存储这些函数/全局变量的 最终内存地址。

延迟绑定优化：
程序首次调用外部函数时，动态链接器才会解析其真实地址并更新 GOT，后续调用直接通过 GOT 跳转，减少启动开销。

2. GOT 的结构
.got 节：存储全局变量的地址。
.got.plt 节：存储外部函数的地址（与 PLT 配合使用）。

(gdb) x/4wx &printf@got.plt  # 查看 printf 的 GOT 条目
(gdb) info functions printf  # 查看 printf 的地址


PLT（Procedure Linkage Table，过程链接表） 是程序动态链接的核心机制之一，用于在运行时解析和调用共享库（如 libc）中的函数。它与 GOT（Global Offset Table，全局偏移表） 协同工作，实现高效的函数地址绑定（即 延迟绑定，Lazy Binding）。以下是其核心原理、工作流程及安全意义的详细解析：

一、PLT 的核心作用
动态链接的桥梁
当程序调用共享库函数（如 printf）时，编译器无法在编译期确定其内存地址（因 ASLR 的存在）。PLT 提供了一层间接跳转，通过 GOT 完成地址的动态解析。

延迟绑定优化
函数地址在 首次调用时解析，后续调用直接使用缓存地址，减少启动开销。

代码与数据分离
PLT 存放可执行代码（跳转逻辑），GOT 存放数据（函数实际地址）。

原理：
栈中必定存有变量的值，当值被当作地址解析时，可以指定地址-》
占位符：addr%k$s，addr为指定的地址，这个会将%s对应为该占位符，因为%s理论上是取对应位置【内容为地址】的内容，取地址时会取addr，进而获取到addr的内容
关键1：格式化字符串为第几个参数-k, 
![image](https://github.com/user-attachments/assets/ba4f7f39-cc7f-4313-8451-b70b603497fa)
* 为什么stack第四个参数记录了占位符【理解是内容必须有个地方存】
技巧：ABBA%p%p%p%p%p, 第几个打印的地址符合占位符前四/八个字符（32/64）特征就是第几个
![image](https://github.com/user-attachments/assets/96cfe1dd-38d5-46bf-aa80-2fb34dd2f492)
如图，第四个 ABBA 0xffc38dc0 0xf7ec67b0 0x804919d 0x41424241 0x70257025

关键2：指定哪些地址
1）需要该程序可访问
![image](https://github.com/user-attachments/assets/68ae4389-f372-4a54-874f-95b5007b1f9c)
![image](https://github.com/user-attachments/assets/bf0dd147-e29c-4061-b925-1a3023deac12)
成功获取scanf地址






### 修改内存
%n,不输出字符，但是把已经成功输出的字符个数写入对应的整型指针参数所指的变量。
#### 修改栈内存
原理同泄露任意地址内存
#### 修改任意地址内存
原理同泄露任意地址内存

*修改为小数字【小于4】
addr赋值为1实现
a%k$naxxaddr
a%k$ naxx addr
第n个参数，n+1, n+2   k=n+2即可


*修改为大数字【小于4】
%n四字节位置修改（需要一次性写入所有长度） %hhn单字节位置修改（按16进制每一位写入四次） %hn双字节位置修改（16*16进制每一位写两次），保证最终4字节连续内容是目标内容即可
0x0804A028, 4字节位置赋值, 可以使用%hhn
p32(0x0804A028)+p32(0x0804A029)+p32(0x0804A02a)+p32(0x0804A02b)+pad1+'%6$hhn'+pad2+'%7$hhn'+pad3+'%8$hhn'+pad4+'%9$hhn'




