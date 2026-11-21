使用`typedef`为一个数据类型起别名

```c
// 基本数据类型
typedef int Integer;

int main()
{
  Integer i = 10;
}
```

```c
// 指针
typedef int *IntP;

int main()
{
  int num = 10;
  IntP p = &num;
}
```

```c
// 字符串
typedef char *String;

int main()
{
  String str = "Hello";
}
```

```c
// 数组
typedef int Array[5];

int main()
{
  Array array = {1, 2, 3, 4, 5};
}
```

```c
// 指针数组
typedef int *ArrayPointer[2];

int main()
{
  int a = 10, b = 20;
  ArrayPointer array = {&a, &b};
}
```

```c
// 函数指针
typedef int (*SumP)(int, int);

int sum(int i, int j)
{
  return i + j;
}

int main()
{
  SumP sumP = &sum;
  (*sumP)(10, 20);
}
```

```c
// 结构体，这里的 Student 可以省略
typedef struct Student
{
  char name[30];
  int age;
  char gender;
  char *address;
} Stu;

int main()
{
  Stu stu1 = {"xiaoming"};
}
```

```c
// 共用体，这里的 Student 可以省略
typedef union Student
{
  int i;
  char c;
} Stu;

int main()
{
  Stu stu = {10};
}
```
