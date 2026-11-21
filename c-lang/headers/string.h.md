- strlen

```c
#include <stdio.h>
#include <string.h>

int main()
{
  char str[] = "Hello";
  printf("%zu\n", strlen(str)); // 5
}
```

- strcpy

```c
#include <stdio.h>
#include <string.h>

int main()
{
  char str[13] = "123456789abcd";

  // strcpy 会把 "World" 连同结尾的 \0 一起复制进去
  // World长度小于原来字符串的长度，后面的内容不会被清除
  strcpy(str, "World");
  printf("%s\n", str); // World

  for (int i = 0; i < 13; i++) // World\0789abcd
  {
    if (str[i] == '\0')
      printf("\\0");
    else
      printf("%c", str[i]);
  }
  printf("\n");
}
```

- strncpy

```c
#include <stdio.h>
#include <string.h>

int main()
{
  char str[13] = "123456789abcd";

  // 将字符串2中前面n个字符复制到字符串1中
  // 但n不能大于字符串1的长度(不包括\0)
  strncpy(str, "World", 2);
  printf("%s\n", str); // Wo3456789abcd

  for (int i = 0; i < 13; i++) // Wo3456789abcd
  {
    if (str[i] == '\0')
      printf("\\0");
    else
      printf("%c", str[i]);
  }
  printf("\n");

  str[5] = '\0';
  printf("%s\n", str); // Wo345
}
```

- strcat

```c
#include <stdio.h>
#include <string.h>

int main()
{
  char str[13] = "Hello";

  // 字符串1必须足够大，以便容纳连接的字符串
  // 连接前两个字符串都有 \0，连接后只在新串后面保留 \0
  strcat(str, "World");
  printf("%s\n", str); // HelloWorld
}
```

- strncat

```c
#include <stdio.h>
#include <string.h>

int main()
{
  char str[13] = "Hello";

  // 将字符串2中前面n个字符连接到字符串1中
  strncat(str, "World", 3);
  printf("%s\n", str); // HelloWor
}
```

- strcmp

将两个字符串从左自右逐个比较ASCII，直到遇到`\0`为止

- 如果全部字符相等，返回0
- 如果返回值是正数，则字符串1大；反之，返回值是负数，则字符串2大

```c
#include <stdio.h>
#include <string.h>

int main()
{
  printf("%d\n", strcmp("Hello", "World")); // -1
}
```
