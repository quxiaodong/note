```c
#include <stdio.h>
#include <time.h>

int main()
{
  time_t timep = time(NULL);
  printf("当前时间戳: %ld\n", timep);
  printf("当前时间是: %s\n", ctime(&timep));
}
```

- difftime

```c
#include <stdio.h>
#include <time.h>
#include <unistd.h>

int main()
{
  time_t time1 = time(NULL);
  sleep(3);
  time_t time2 = time(NULL);
  printf("%lf\n", difftime(time2, time1)); // 3.000000
}
```
