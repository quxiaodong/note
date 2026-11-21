- exit: 用来终止整个程序的运行

```c
#include <stdlib.h>

int main()
{
  exit(EXIT_SUCCESS); // 程序正常结束，等同于 exit(0)
  exit(EXIT_FAILURE); // 程序异常中止，等同于 exit(1)
}
```

- atexit: 用来登记`exit`执行时额外执行的函数

```c
#include <stdio.h>
#include <stdlib.h>

void print()
{
  printf("网络连接失败\n");
}

int main()
{
  atexit(print);
  exit(EXIT_FAILURE); // 执行时会自动调用atexit注册的print函数，然后再中止程序
}
```

> atexit的参数是一个函数指针，这个函数不能接受参数

- atoi: 字符串转成整形
- atof: 字符串转成浮点型

```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
  char str1[10] = "10";
  printf("%d\n", atoi(str1)); // 10

  char str2[10] = "3.14";
  printf("%f\n", atof(str2)); // 3.14
}
```
