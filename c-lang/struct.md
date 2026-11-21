```text
struct 结构体名 {
  数据类型1 成员名1;
  数据类型2 成员名2;
};
```

```c
#include <stdio.h>
#include <string.h>

struct Student
{
  char name[30];
  int age;
  char gender;
  char *address;
} stu4 = {"xiaoming"}, stu5; // 方式四，以这种方式创建变量时，Student 可以省略

int main()
{
  // 方式一
  struct Student stu1;
  strcpy(stu1.name, "xiaoming");
  stu1.age = 20;
  stu1.gender = 'M';
  stu1.address = "address1";

  // 方式二
  struct Student stu2 = {"xiaohong", 18, 'F', "address2"};

  // 方式三
  struct Student stu3 = {.name = "xiaoqing", .age = 22, .gender = 'F', .address = "address3"};
}
```

#### 嵌套

```c
// 嵌套方式一
struct Name
{
  char *firstName;
  char *lastName;
};

struct Student
{
  struct Name name;
  int age;
  char gender;
};

int main()
{
  // 赋值方式一
  struct Student stu1;
  stu1.name.firstName = "xiaoming";

  // 赋值方式二
  struct Student stu2 = {{"xiaoming", "huag"}, 20, 'M'};

  // 赋值方式三
  struct Student stu3 = {.name = {"xiaoming", "huag"}};

  // 赋值方式四
  struct Student stu4 = {.name = {.firstName = "xiaoming"}};

  // 赋值方式五
  struct Student stu5 = {.name.firstName = "xiaoming", .name.lastName = "huang"};
}
```

```c
// 嵌套方式二
struct Student
{
  struct
  {
    char *firstName;
    char *lastName;
  } name;
  int age;
  char gender;
};

int main()
{
  struct Student stu;
  stu.name.firstName = "xiaoming";
}
```

```c
// 单链表
struct Node
{
  int data;
  struct Node *next;
};

int main()
{
  struct Node node1 = {1};
  struct Node node2 = {2, &node1};
}
```

```c
// 二叉树
struct Node
{
  int data;
  struct Node *left;
  struct Node *right;
};

int main()
{
  struct Node left = {1};
  struct Node right = {2};
  struct Node node = {3, &left, &right};
}
```

#### 内存空间

结构体占用的内存空间并不是简单把所有成员的大小相加，而是要考虑内存对齐（alignment）和填充（padding）

> 结构体的总大小遵循以下原则：
>
> 1. 成员按声明顺序依次分配内存
> 2. 每个成员的起始地址，必须是它自身对齐值的整数倍
> 3. 结构体总大小必须是最大成员对齐值的整数倍

```c
#include <stdio.h>

struct Node
{
  int i;  // 4 字节
  char c; // 1字节
};

int main()
{
  // 第一个成员是int类型，从0开始，占用4个字节，0是4的整数倍
  // 第二个成员是char类型，从4开始，占用1个字节
  // 总共是5个字节
  // 最大成员是int类型，5不是4的倍数，所以Node占用8个字节
  printf("%zu\n", sizeof(struct Node)); // 8

  struct Node node = {10, 'A'};
  printf("%p\n", &node.i); // 0x16fcea578 -> 8 9 a b
  printf("%p\n", &node.c); // 0x16fcea57c -> c
}
```

```c
#include <stdio.h>

struct Node
{
  int i;  // 4 字节
  char c; // 1字节
  int j;  // 4 字节
};

int main()
{
  // 第一个成员是int类型，从0开始，占用4个字节，0是4的整数倍
  // 第二个成员是char类型，从4开始，占用1个字节
  // 第三个成员是int类型，从5开始，但5不是4的倍数，所以第三个成员从8开始，占用4个字节
  // 总共是12个字节
  // 最大成员是int类型，12是4的倍数，所以Node占用12个字节
  printf("%zu\n", sizeof(struct Node)); // 12

  struct Node node = {10, 'A', 20};
  printf("%p\n", &node.i); // 0x16d462570 -> 0 1 2 3
  printf("%p\n", &node.c); // 0x16d462574 -> 4
  printf("%p\n", &node.j); // 0x16d462578 -> 8 9 a b
}
```

#### 数组

```c
#include <stdio.h>

struct Student
{
  char name[30];
  int age;
  char gender;
  char *address;
} stus2[2], stus3[2] = {{.name = "xiaoming", .gender = 'M'}}; // 方法二

int main()
{
  struct Student stu1 = {"xiaohong", 18, 'F', "address2"};

  struct Student stu2 = {.name = "xiaoqing", .age = 22, .gender = 'F', .address = "address3"};

  struct Student stus1[2] = {stu1, stu2}; // 方法一
  for (int i = 0; i < 2; i++)
  {
    struct Student *p = &stus1[i];
    printf("%s %d %c\n", p->name, (*p).age, stus1[i].gender); // 三种输出方式
  }
}
```

#### 指针

指针指向结构体变量的起始地址

```text
struct 结构体名 *指针;
```

```c
#include <stdio.h>
#include <string.h>

struct Student
{
  char name[30];
  int age;
} *p2; // 方法二

void changeName(struct Student *stu)
{
  strcpy((*stu).name, "xiaohong");
}

int main()
{
  struct Student stu = {"xiaoming", 18};
  struct Student *p1 = &stu; // 方法一
  printf("%s\n", (*p1).name);
  changeName(p1);
  printf("%s\n", (*p1).name);
}
```

#### -> 操作符

```c
#include <stdio.h>

struct Student
{
  char name[30];
  int age;
};

void changeAge(struct Student *stu)
{
  stu->age++;
}

int main()
{
  struct Student stu = {"xiaoming", 18};
  changeAge(&stu);
  printf("%d\n", (&stu)->age);
}
```

#### malloc

```c
#include <stdlib.h>

struct Node
{
  int data;
  struct Node *left;
  struct Node *right;
};

int main()
{
  struct Node *node = (struct Node *)malloc(sizeof(struct Node));
  if (node == NULL)
  {
    return 1;
  }
  node->left = NULL;
  node->right = NULL;

  free(node);
}
```
