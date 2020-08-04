# json 反序列化

# 基础类型
```cpp
DeSerializer<json_deserialize_adapter> de;
de.parse("true");
bool v;
de.DeSerialize(v);

int v= 0;
de.parse("3");
de.DeSerialize(v);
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

manager_mode v;
de.parse("2");
de.Deserialize(v);  //slave

de.enum_with_str(true);
de.parse("slave");
de.DeSerialize(v); // slave

de.parse("manager::master");
de.DeSerialize(v);      //master

```

# 数组
```cpp

int v[2] = {0};
de.parse("[3,9]");
de.DeSerialize(v);

char v[10] = {0};
de.parse("hello");
de.DeSerialize(v);


std::pair<int, int> v;
de.parse("{\"5\":-1234}")
de.DeSerialize(v);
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


# struct
struct中使用META宏定义了元数据后，可以进行反序列化，支持如下字段类型：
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
st v;
de.parse(R"({"val":true,"vi":13,"vf":2.200000047683716,"vs":"this is a test for meta","vcs":"hello world","vv":[3,9,100]})");
de.DeSerialize(v);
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

# 与序列化的区别
### json中字段可以不完整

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
st v{false, 3, 1.1f, "", "", {}};
de.parse(R"({"val":true,"vi":13})");
de.DeSerialize(v); // val=true, vi=13, vf=1.1f, vs="", vcs="", vv is empty
```

### json中字段顺序可以乱序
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
st v{false, 3, 1.1f, "", "", {}};
de.parse(R"({"vi":13,"val":true})");
de.DeSerialize(v); // val=true, vi=13, vf=1.1f, vs="", vcs="", vv is empty
```