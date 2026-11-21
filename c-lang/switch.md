> 表达式：计算结果只能为(字符或整数)<br>
> case：值只能是(字符或整数)的字面量，不能是变量

```c
/**
 * switch(表达式) {
 *  case 值1:
 *    语句1;
 *    break;
 *  case 值2:
 *    语句2;
 *    break;
 *  default:
 *    语句;
 *    break;
 * }
 */
#include <stdio.h>

int main()
{
  int week;
  printf("输入数字：");
  scanf("%d", &week);

  switch (week)
  {
  case 1:
    printf("星期一\n");
    break;
  case 2:
    printf("星期二\n");
    break;
  case 3:
    printf("星期三\n");
    break;
  case 4:
    printf("星期四\n");
    break;
  case 5:
    printf("星期五\n");
    break;
  case 6:
    printf("星期六\n");
    break;
  case 7:
    printf("星期日\n");
    break;
  default:
    printf("输入无效，请输入1~7之间的数字。\n");
  }
}
```
