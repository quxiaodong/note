> 如果判断结果是一个数字，那么 0 表示假，非 0 表示真

```c
#include <stdio.h>

int main()
{
  int score;
  printf("输入成绩：");
  scanf("%d", &score);

  if (score < 60)
  {
    printf("垃圾\n");
  }
  else if (score >= 60 && score < 70)
  {
    printf("及格\n");
  }
  else if (score >= 70 && score < 80)
  {
    printf("良好\n");
  }
  else
  {
    printf("优秀\n");
  }
}
```
