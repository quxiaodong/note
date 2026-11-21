用于自定义可以灵活变更的数据结构

```text
union 共用体名 {
  数据类型 成员1;
  数据类型 成员2;
};
```

```c
#include <stdio.h>

union Money
{
  int i;
  double d;
  char *s;
} money2 = {.i = 10}, money3 = {20}; // 方式二

int main()
{
  union Money money; // 方式一
  money.i = 100;
  printf("%d\n", money.i);

  money.s = "100万";
  printf("%s\n", money.s);

  // 只能给一个变量进行赋值，第二次赋值会覆盖原有的数据
  printf("%d\n", money.i);

  // 所有成员共用一个内存空间，所占的内存空间是最长成员的长度，受内存对齐影响
  printf("%zu\n", sizeof(union Money)); // 8
}
```

#### -> 操作符

```c
#include <stdio.h>

union Money
{
  int i;
} money;

int main()
{
  union Money *p = &money;
  p->i = 100;
  printf("%d\n", p->i);
}
```
