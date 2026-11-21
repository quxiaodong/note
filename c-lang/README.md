```c
/**
 * 1个字节(Byte) = 8位(bit)
 * 在以字节为寻址单位的系统中，一个内存地址对应一个字节。
 *
 * 以 int 占用4个字节为例，整数 10 在内存中表示如下：
 * 对应内容  0000 0000  0000 0000  0000 0000  0000 1010
 * 对应字节  ↑ 第4字节   ↑ 第3字节   ↑ 第2字节   ↑ 第1字节
 * 内存地址  0x1003     0x1002     0x1001     0x1000
 *           高位                              低位
 *
 * 以 char 占用1个字节为例，ASCII编码的字符 A 在内存中表示如下：
 * 对应内容  0100 0001
 * 对应字节  ↑ 第1字节
 * 内存地址  0x1000
 */

// c语言中使用 sizeof 来得到某个类型占用的字节大小
sizeof(int)
```

```
假设某个类型占用 n 个字节，1个字节=8位
有符号里面，符号位0表示正数，1表示负数
有符号最小值是 -2^((n * 8) - 1)
有符号最大值是  2^((n * 8) - 1) - 1
无符号最大值是  2^(n * 8) - 1
```

| 有符号类型    | 最小值      | 最大值      | 无符号类型                         | 最小值 | 最大值       |
| ------------- | ----------- | ----------- | ---------------------------------- | ------ | ------------ |
| `char`        | `CHAR_MIN`  | `CHAR_MAX`  | char是有符号还是无符号取决于编译器 |        |
| `signed char` | `SCHAR_MIN` | `SCHAR_MAX` | `unsigned char`                    | `0`    | `UCHAR_MAX`  |
| `short`       | `SHRT_MIN`  | `SHRT_MAX`  | `unsigned short`                   | `0`    | `USHRT_MAX`  |
| `int`         | `INT_MIN`   | `INT_MAX`   | `unsigned int`                     | `0`    | `UINT_MAX`   |
| `long`        | `LONG_MIN`  | `LONG_MAX`  | `unsigned long`                    | `0`    | `ULONG_MAX`  |
| `long long`   | `LLONG_MIN` | `LLONG_MAX` | `unsigned long long`               | `0`    | `ULLONG_MAX` |

```c
#include <stdio.h>
#include <limits.h>

int main()
{
  printf("INT_MIN = %d\n", INT_MIN);
  printf("INT_MAX = %d\n", INT_MAX);
  printf("CHAR_BIT = %d\n", CHAR_BIT); // CHAR_BIT 表示一个 char（即一个字节）包含的位数
}
```

```c
#include <stdio.h>

int main()
{
  int i1 = 10, i2 = 20;
  char *c1 = "Hello", *c2 = "Hello";

  printf("%p %p\n", &i1, &i2); // 0x16b21e57c 0x16b21e578
  // 如果程序里出现了多个完全一样的字符串字面量，编译器会只存一份
  // 所有指向这个字符串的指针，都会指向同一个地址
  // 因此，不能使用 c1[0] = 'h'
  printf("%p %p\n", c1, c2); // 0x104be04ec 0x104be04ec
}
```

- [gcc](/c-lang/gcc.md)
- [输入输出](/c-lang/输入输出.md)
- [数据类型](/c-lang/数据类型.md)
- [类型转换](/c-lang/类型转换.md)
- [变量](/c-lang/变量.md)
- [进制](/c-lang/进制.md)
- [函数](/c-lang/函数.md)
- [数组](/c-lang/数组.md)
- [指针](/c-lang/指针.md)
- [函数与指针](/c-lang/函数与指针.md)
- [数组与指针](/c-lang/数组与指针.md)
- [const](/c-lang/const.md)
- [if](/c-lang/if.md)
- [switch](/c-lang/switch.md)
- [for](/c-lang/for.md)
- [while](/c-lang/while.md)
- [do-while](/c-lang/do-while.md)
- [break](/c-lang/break.md)
- [return](/c-lang/return.md)
- [continue](/c-lang/continue.md)
- [goto](/c-lang/goto.md)
- [enum](/c-lang/enum.md)
- [union](/c-lang/union.md)
- [struct](/c-lang/struct.md)
- [typedef](/c-lang/typedef.md)
- [module](/c-lang/module.md)
- [math.h](/c-lang/headers/math.h.md)
- [time.h](/c-lang/headers/time.h.md)
- [stdio.h](/c-lang/headers/stdio.h.md)
- [string.h](/c-lang/headers/string.h.md)
- [stdlib.h](/c-lang/headers/stdlib.h.md)
