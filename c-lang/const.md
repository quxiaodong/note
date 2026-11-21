```c
// c99之前
#include <stdio.h>
#define ORDER_CREATE 1

int main()
{
  printf("%d", ORDER_CREATE);
}
```

```c
// c99新增
int main()
{
  const int ORDER_CREATE = 1;
}
```

#### 函数

```c
void func(const int i)
{
  i++; // 报错
}
```

#### 数组

```c
int main()
{
  const int array[] = {1, 2, 3};
  array[0] = 10; // 报错
}
```

#### 指针

```c
// 指针常量：指向常量的指针
int main()
{
  int i = 10;
  const int *p = &i;
  *p = 20; // 报错
}
```

```c
// 常量指针
int main()
{
  int i1 = 10, i2 = 20;
  int *const p = &i1;
  p = &i2; // 报错
}
```

```c
// 常量
int main()
{
  int i1 = 10, i2 = 20;
  const int *const p = &i1;
  *p = 20; // 报错
  p = &i2; // 报错
}
```

#### 结构体

```c
struct Point
{
  const int x;
  const int y;
};

int main()
{
  struct Point p = {10, 20};
  p.x = 20; // 报错
}
```
