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
### 修改内存
#### 修改栈内存
#### 修改任意地址内存