# json 序列化

# 基础类型
```cpp
Serializer<json_serialize_adapter> se;
se.Serialize(true);
cout <<< se.get_adapter().str() // true

se.Serialize(1) // 1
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

Serializer<json_serialize_adapter> se;
se.Serialize(master);
cout <<< se.get_adapter().str() // 1

se.enum_with_str(true)
se.Serialize(slave) // manager::slave

```

# 数组
```cpp
int v[2]{ 3, 9 };

Serializer<json_serialize_adapter> se;
se.Serialize(v);
cout <<< se.get_adapter().str() // [3,9]

char v[10] = { "hello" };
se.Serialize(v) // "hello"

std::array<int, 3> v{ 5, -1234, 3 };
se.Serialize(v) // [5,-1234,3]

std::tuple<int, int> vt{ 5, -1234};
se.Serialize(v) // [5,-1234]

std::pair<int, int> v{ 5, -1234 };
se.Serialize(v) // {"5":-1234}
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
Serializer<json_serialize_adapter> se;

std::vector<int> v = { 3, 9 };
se.Serialize(v);
cout <<< se.get_adapter().str() // [3,9]

std::list<int> v = { 3, 9 };
se.Serialize(v) // [3,9]

std::set<int> v = { 3, 9 };
se.Serialize(v) // [3,9]

std::map<int, int> v = { { 3, 9 },{ 2,4 } };
se.Serialize(v) // {"2":4,"3":9}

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
se.Serialize(v) // {"val":true,"vi":13,"vf":2.200000047683716,"vs":"this is a test for meta","vcs":"hello world","vv":[3,9,100]}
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
se.Serialize(v) // {"val":true,"vi":13,"vm":{"-1":"age","2":"name","9":"test"},"vf":2.200000047683716,"vs":"this is a test for meta","vcs":"hello world","vp":{"age":3,"name":"demo"}}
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