# xml 序列化

# 与json区别
### 没有根节点，则使用"+"代替根节点
```cpp
se.Serialize(true);
<+>true</+>

se.Serialize(true, "test");
<test>true</test>
```

### 数组的元素使用"+"
```cpp
int v[2]{3, 9};
se.Serialize(v);
<+>
    <+>3</+>
    <+>9</+>
</+>
```

### 键值对的key中包含特殊字符，特殊处理
```cpp
std::pair<string, int> v{ "this_is_for_test", -1234 };
se.Serialize(v);

<+>
    <this_is_for_test>-1234</this_is_for_test>
</+>
```

```cpp
std::pair<string, int> v{ "this is for test", -1234 };
se.Serialize(v);

<+>
    <@key name="this is for test">-1234</@key>
</+>
```

### 特殊字符
- @
- ,
- .
- <
- >
- \
- "
- '
- /
- &
- ;
-  (空格)
- \t
- \r
- \n


# 基础类型
```cpp
Serializer<xml_serialize_adapter> se;
se.Serialize(true);
cout <<< se.get_adapter().str() // <+>true</+>

se.Serialize(1) // <+>1</+>
...
```

# 枚举
```cpp
enum mananger_mode
{
    master = 1,
    slave = 2,
}
REG_ENUM(manager_mode, master, slave);

Serializer<xml_serialize_adapter> se;
se.Serialize(master);
cout <<< se.get_adapter().str() // <+>1</+>

se.enum_with_str(true)
se.Serialize(slave) // <+>manager_mode::master</+>

```

# 数组
```cpp
int v[2]{ 3, 9 };

Serializer<xml_serialize_adapter> se;
se.Serialize(v);
cout <<< se.get_adapter().str();
/*
<+>
    <+>3</+>
    <+>9</+>
</+>
*/
```
```cpp
char v[10] = { "hello" };
se.Serialize(v) // <+>hello</+>

std::pair<int, int> v{ 5, -1234 };
se.Serialize(v);

/*
<+>
    <5>-1234</5>
</+>
*/
```

# 标准库
支持的标准库类型：
- tuple
- pair
- vector
- list
- set
- unordered_set
- map
- unordered_map
- queue
- stack
- priority_queue


```cpp
Serializer<xml_serialize_adapter> se;

std::vector<int> v = { 3, 9 };
se.Serialize(v);
cout <<< se.get_adapter().str();
/*
<+>
    <+>3</+>
    <+>9</+>
</+>
*/

```
```cpp

std::map<int, int> v = { { 3, 9 },{ 2,4 } };
se.Serialize(v);
/*
<+>
    <2>4</2>
    <3>9</3>
</+>
*/

```

# struct
struct中使用META宏定义了元数据后，可以进行序列化，支持如下字段类型：
- 基础类型
- 枚举
- 数组
- 标准库等
- struct with META

```cpp
struct st
{
    bool val;
    int vi;
    float vf;
    string vs;
    char vcs[16];
    vector<int> vv;
    META(val, vi, vf, vs, vcs, vv);
};
st v = { true,  13, 2.2f, "this is a test for meta", "hello world",{ 3, 9, 100 } };
se.Serialize(v);
/*
<+>
    <val>true</val>
    <vi>13</vi>
    <vf>2.20000005</vf>
    <vs>this is a test for meta</vs>
    <vcs>hello world</vcs>
</+>
*/
```

```cpp
struct person
{
    int age;
    string name;
    META(age, name);
};
struct st
{
    bool val;
    int vi;
    map<int, string> vm;
    float vf;
    string vs;
    char vcs[16];
    person vp;
    META(val, vi, vm, vf, vs, vcs, vp);
};
st v = { true,  13,{ { 2, "name" },{ 9, "test" },{ -1, "age" } }, 2.2f, "this is a test for meta", "hello world",{ 3, "demo" } };
se.Serialize(v);

/*
<+>
    <val>true</val>
    <vi>13</vi>
    <vm>
        <-1>age</-1>
        <2>name</2>
        <9>test</9>
    </vm>
    <vf>2.20000005</vf>
    <vs>this is a test for meta</vs>
    <vcs>hello world</vcs>
    <vp>
        <age>3</age>
        <name>demo</name>
        <t>
            <f>-100.235001</f>
            <c>10</c>
        </t>
    </vp>
</+>
*/
```



# 其他类型
- 与标准库对应的boost容器结构
- 按照标准库规范实现的容器
- 实现begin和end方法的单元素容器


# 不支持类型
- 指针
- 智能指针
- boost::variant
- boost::any
- boost::optional