> break只会对最靠近它的那个循环生效

```c
#include <stdio.h>

int main()
{
  unsigned int count = 0;

  for (count = 0; count < 10; count++)
  {
    if (count == 5)
    {
      break; // 结束当前循环
    }
    printf("%d\n", count);
  }
}
```
