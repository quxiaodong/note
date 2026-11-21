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

- srand
- rand

> c语言中的获取随机数是通过线性同余实现的`Xn = (a * Xn + b) mod m`<br>
> Xn 表示上一个随机数，a、b、m 是设定参数<br>
> int prev = 1;<br>
> int next = (31 * prev + 13) % 100;

```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
  srand(1); // 设置初始值
  for (int i = 0; i < 5; i++)
  {
    printf("%d\n", rand()); // 每次运行程序都会得到相同的随机数序列
  }
}
```

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main()
{
  srand(time(NULL)); // 设置初始值为当前时间
  for (int i = 0; i < 5; i++)
  {
    printf("%d\n", rand());
  }
}
```

```c
// 限制随机数范围：rand() % (max - min + 1) + min
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main()
{
  srand(time(NULL));
  for (int i = 0; i < 5; i++)
  {
    printf("%d\n", rand() % 100 + 1);
  }
}
```

- malloc

在内存的动态存储区(堆)中分配一个长度为size的连续空间，返回的指针类型为void，如果分配不成功，返回NULL

```text
void *malloc(unsigned int size);
```

```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
  int *i = (int *)malloc(sizeof(int));
  if (i != NULL)
  {
    *i = 10;
    printf("%d\n", *i);

    free(i);
  }
}
```

- calloc

在内存的动态存储区(堆区)中分配n个，单位长度为size的连续空间，适合为一维数组开辟空间

```text
void *calloc(unsigned int n, unsigned int size);
```

```c
#include <stdio.h>
#include <stdlib.h>

int main()
{
  int *array = (int *)calloc(10, sizeof(int));
  for (int i = 0; i < 10; i++)
  {
    printf("%d\n", array[i]); // 0，默认初始化为0
  }
}
```

- realloc

重新分配malloc或calloc的空间大小

```text
void *realloc(void* p, unsigned int size);
```

```c
#include <stdlib.h>

int main()
{
  int *i = (int *)malloc(sizeof(int) * 10);
  i = (int *)realloc(i, sizeof(int) * 100);
}
```
