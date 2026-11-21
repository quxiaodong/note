默认从0开始，依次递增

```c
#include <stdio.h>

enum SEX
{
  MALE,
  FEMALE,
  OTHER = 10, // 手动指定
  UNKNOWN
};

int main()
{
  printf("%d", MALE); // 0
}
```
