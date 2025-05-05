# 1.ELF文件简介
Linux的目标文件，Executable and Linkable Format；
Linux 和 Windows 可执行文件格式：ELF 与 PE
目标文件由汇编器和链接器创建，是文本程序的二进制形式，可以直接在处理器上运行。那些需要虚拟机才能够执行的程序 (Java) 不属于这一范围【非shell等脚本文件，计算机可直接执行的二进制文件】。

# 2.类型
2.1可执行文件
linux执行的程序

2.2可重定位文件
包含由编译器生成的代码以及数据。链接器会将它与其它目标文件链接起来从而创建可执行文件或者共享目标文件。.o
主要用途
模块化编程：将代码拆分为多个 .c 文件，分别编译为 .o 文件，再链接为单一可执行文件。
静态库（.a 文件）：静态库本质上是多个可重定位文件的集合（通过 ar 工具打包）。
增量编译：仅重新编译修改过的源文件，避免全量编译。

2.3共享目标文件
包含代码和数据，这种文件是我们所称的库文件，一般以 .so 结尾。一般情况下，它有以下两种使用情景：
链接器（Link eDitor, ld）可能会处理它和其它可重定位文件以及共享目标文件，生成另外一个目标文件。
动态链接器（Dynamic Linker）将它与可执行文件以及其它共享目标组合在一起生成进程镜像。

2.4 对比
![image](https://github.com/user-attachments/assets/8b015a26-4708-41d6-a261-5fddc7e1e8d5)

# 3.文件格式
链接视图，执行视图
![image](https://github.com/user-attachments/assets/667229e1-4c75-4695-8e60-acc27e075f36)
## 3.1链接视图

文件开始处是 ELF 头部（ ELF Header），它给出了整个文件的组织情况。

如果程序头部表（Program Header Table）存在的话，它会告诉系统如何创建进程。用于生成进程的目标文件必须具有程序头部表，但是重定位文件不需要这个表。

节区部分包含在链接视图中要使用的大部分信息：指令、数据、符号表、重定位信息等等。

节区头部表（Section Header Table）包含了描述文件节区的信息，每个节区在表中都有一个表项，会给出节区名称、节区大小等信息。用于链接的目标文件必须有节区头部表，其它目标文件则无所谓，可以有，也可以没有。

## 3.2执行视图
与链接视图比较，segment替换了section，程序头部表必定存在，节区头部表一般不存在

# 4.ELF Header
ELF Header 描述了 ELF 文件的概要信息，利用这个数据结构可以索引到 ELF 文件的全部信息
位于目标文件开头

`
`#define EI_NIDENT   16`
`typedef struct {`
    `unsigned char   e_ident[EI_NIDENT];`
    `ELF32_Half      e_type;`
    `ELF32_Half      e_machine;`
    `ELF32_Word      e_version;`
    `ELF32_Addr      e_entry;`
    `ELF32_Off       e_phoff;`
    `ELF32_Off       e_shoff;`
    `ELF32_Word      e_flags;`
    `ELF32_Half      e_ehsize;`
    `ELF32_Half      e_phentsize;`
    `ELF32_Half      e_phnum;`
    `ELF32_Half      e_shentsize;`
    `ELF32_Half      e_shnum;`
    `ELF32_Half      e_shstrndx;`
`} Elf32_Ehdr;`
`

## 4.1 e_ident
16字节数组，
![image](https://github.com/user-attachments/assets/8edc7ad3-51a6-4b4e-9959-183f1e2d8ec2)

文件的头 4 个字节，被称作 “魔数”，固定为0x7FELF，标识该文件是一个 ELF 目标文件
EI_CLASS，32/64位
EI_DATA，多字节数据存储方式——小端/大端
EI_VERSION，ELF 头的版本号【无意义】，内容同e_version
EI_PAD，余下的字节被填充为0
![image](https://github.com/user-attachments/assets/5f55eaee-6a44-4efc-9979-5e6baf18399c)


## 4.2 e_type，2字节
表示ELF目标文件类型，新增核心转储文件【程序异常终止生成的快照】

## 4.3 e_machine，2字节
可以运行的机器架构

## 4.4 e_version，4字节
标识目标文件的版本

## 4.5 e_entry，4/8字节
可执行文件需要，其他文件为0；进程入口虚拟地址
![image](https://github.com/user-attachments/assets/5433e80f-ae43-4e0e-8697-0d302625aea7)
![image](https://github.com/user-attachments/assets/aa035b1f-e3c2-437e-86ad-4a6f7f8f84f4)

## 4.6 e_phoff，4字节/8字节
起始地址偏移，程序头表开始的位置
e_phoff与之后要介绍的e_phentsize和e_phnum这三个成员描述了 ELF 文件中关于程序头表部分的信息，e_phoff：起始地址偏移，程序头表开始的位置；e_phentsize：程序头表中每个表项的大小；e_phnum：表项的数量。

## 4.7 e_shoff，4字节/8字节
节头表在文件中的字节偏移
e_shoff与之后要介绍的e_shentsize和e_shnum这三个成员描述了 ELF 文件中关于节头表部分的信息，e_shoff：起始地址偏移，节头表开始的位置；e_shentsize：节头表中每个表项的大小；e_shnum：表项的数量。

## 4.8 e_flag，4字节/8字节
文件中与特定处理器相关的标志
一般全0

## 4.9 e_ehsize，2字节
ELF Header长度，36+4*4/36+4*8

## 4.10 e_phentsize，2字节
程序头部表中每个表项的字节长度。每个表项的大小相同

## 4.11 e_phnum，2字节
程序头部表的项数，e_phnum 与 e_phentsize 的乘积即为程序头部表的字节长度。如果文件中没有程序头部表，则该项值为 0。

## 4.12 e_shentsize，2字节
节头的字节长度。一个节头是节头表中的一项；节头表中所有项占据的空间大小相同。

## 4.13 e_shnum，2字节
这一项给出节头表中的项数， e_shnum 与 e_shentsize 的乘积即为节头表的字节长度。如果文件中没有节头表，则该项值为 0。

## 4.14 e_shstrndx，2字节
这一项给出节头表中与节名字符串表相关的表项的索引值（Section Header table InDeX related with section name STRing table）。如果文件中没有节名字符串表，则该项值为SHN_UNDEF。关于细节的介绍，请参考后面的 “节” 和“字符串表”部分。

# 5.程序头表


# 拓展
## 1.位域
位段（或称“位域”，Bit field）为一种[数据结构]，可以把数据以[位]的形式紧凑的储存，并允许程序员对此结构的位进行操作。这种数据结构的好处：
可以使数据单元节省储存空间，当程序需要成千上万个数据单元时，这种方法就显得尤为重要。
位段可以很方便的访问一个[整数]值的部分内容从而可以简化程序源代码。
而位域这种数据结构的缺点在于，其内存分配与内存对齐的实现方式依赖于具体的机器和系统，在不同的平台可能有不同的结果，这导致了位段在本质上是不可移植的。
## 2.大小端
大端（Big Endian）和小端（Little Endian）的区别主要体现在字节序的排列上，特别是在多字节数据的存储和传输过程中。以下是两者的详细区别：

一、定义与背景

大端（Big Endian）：指最高有效位（MSB）存储在低位内存地址，而最低有效位（LSB）存储在高位内存地址的方式。这种方式也被称为网络字节序。
小端（Little Endian）：指最高有效位（MSB）存储在高位内存地址，而最低有效位（LSB）存储在低位内存地址的方式。这种方式是许多现代计算机系统中常用的字节序。
二、具体表现与示例

假设我们有一个四字节的整数   0x12345678  ，在大端和小端系统中的存储方式如下：

大端系统：
内存地址从低到高：78 56 34 12
最低有效位（LSB）存储在较高的内存地址，最高有效位（MSB）存储在较低的内存地址。
小端系统：
内存地址从低到高：12 34 56 78
最低有效位（LSB）存储在较低的内存地址，最高有效位（MSB）存储在较高的内存地址。
三、影响与用途

跨平台通信：由于大端和小端系统对多字节数据的存储方式不同，因此在跨平台通信时需要注意字节序的问题。例如，在网络通信中，通常采用大端（网络字节序）作为统一的字节序标准。
编程与调试：在编程过程中，了解目标系统的字节序有助于正确处理多字节数据。在调试过程中，字节序问题可能导致数据解析错误，因此需要注意检查相关代码。

