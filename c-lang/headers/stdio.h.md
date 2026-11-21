- sprintf

```c
#include <stdio.h>

int main()
{
  char str[100];
  sprintf(str, "name: %s, age: %d", "xiaoming", 20);
  printf("%s\n", str); // name: xiaoming, age: 20
}
```
