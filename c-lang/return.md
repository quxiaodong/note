```c
#include <stdio.h>

int main()
{
  unsigned int count = 0;

  for (count = 0; count < 10; count++)
  {
    if (count == 5)
    {
      return 0; // 结束当前循环
    }
    printf("%d\n", count);
  }
}
```
