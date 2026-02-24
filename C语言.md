# C

## 1.结构体

### 基本结构：

``` c
struct student{
    int ID;
    char name[10];
    short age;
};
```

**注意：**这里的student是**结构体类型**，相当于自定义个结构体的模板，而不是独立的变量。里面的成员只是属性，不能进行赋值。



### 创建结构体变量，赋值：

```C 
struct student student1;
student1.ID =  1;
strcpy(student1.name,"dell");
student1.age = 18;
```

**注意：**字符串赋值使用`strcpy();`



## 2.` ->`操作符

结构体指针操作符。

```c
struct student{
    char name[10];
    short age;
};

struct student student1;
student1.name = "XXX";
student1.age = 12;

struct student *p = &student1;
p->name  = "XXX";
p->age = 12;
```

