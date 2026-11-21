```c
#include <stdio.h>

int main()
{
  unsigned int count = 0;

  for (count = 0; count < 10; count++)
  {
    if (count == 5)
    {
      goto print; // 跳到对应语句
    }
    printf("%d\n", count);
  }

print:
  printf("goto\n");
}
```
