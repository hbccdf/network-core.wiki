# 二进制 序列化

# 使用方法
```cpp
GameObjectStream gos;
Serializer<gos_serialize_adapter> se{ gos };
DeSerializer<gos_deserialize_adapter> de{ gos };
```

# 支持大小端
小端：
```cpp
GameObjectStream gos;
Serializer<gos_serialize_adapter> se{ gos, false };
DeSerializer<gos_deserialize_adapter> de{ gos, false };
```
大端：
```cpp
GameObjectStream gos;
Serializer<gos_serialize_adapter> se{ gos, true };
DeSerializer<gos_deserialize_adapter> de{ gos, true };
```
默认为小端

# 基础类型
```cpp
bool v = true;
se.Serialize(v);
bool dv;
de.DeSerialize(dv);
assert_eq(v, dv);
```

```cpp
int v = 159 * 1024;
se.Serialize(v);
int dv;
de.DeSerialize(dv);
assert_eq(v, dv);
```

```cpp
double v = 9.999345;
se.Serialize(v);
double dv;
de.DeSerialize(dv);
assert_double_eq(v, dv);
```

```cpp
string v = "this is a test";
se.Serialize(v);
string dv;
de.DeSerialize(dv);
assert_streq(v.c_str(), dv.c_str());
```

# 枚举
```cpp
enum class en { val = 1, val2 = 4 };
en v = en::val2;
en dv;
se.Serialize(v);
de.DeSerialize(dv);
assert_eq(v, dv);

```

# 数组
```cpp
int v[2] = { 3, 9 };
se.Serialize(v);
int dv[2];
de.DeSerialize(dv);
assert_array(v, dv);
```

```cpp
float v[4] = { 3.1f, 9.4f, -11.1f, 9999.3f };
se.Serialize(v);
float dv[4];
de.DeSerialize(dv);
assert_array(v, dv);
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
std::tuple<int, int> v(3, 9);
std::tuple<int, int> dv;
se.Serialize(v);
de.DeSerialize(dv);
assert_eq(std::get<0>(v), std::get<0>(dv));
assert_eq(std::get<1>(v), std::get<1>(dv));
```

```cpp
std::pair<int, int> v = { 3, 9 };
std::pair<int, int> dv;
se.Serialize(v);
de.DeSerialize(dv);
assert_eq(v.first, dv.first);
assert_eq(v.second, dv.second);
```

```cpp
std::vector<int> v = { 3, 9 };
std::vector<int> dv;
se.Serialize(v);
de.DeSerialize(dv);
for (size_t i = 0; i < v.size(); i++)
{
    assert_eq(v[i], dv[i]);
}
```

```cpp
std::set<int> v = { 3, 9 };
std::set<int> dv;
se.Serialize(v);
de.DeSerialize(dv);
auto v_it = v.begin();
auto dv_it = dv.begin();
while (v_it != v.end())
{
    assert_eq(*v_it, *dv_it);
    ++v_it;
    ++dv_it;
}
```

```cpp
std::map<int, int> v = { { 3, 9 }, {2,4} };
std::map<int, int> dv;
se.Serialize(v);
de.DeSerialize(dv);
auto v_it = v.begin();
auto dv_it = dv.begin();
while (v_it != v.end())
{
    assert_eq(v_it->first, dv_it->first);
    assert_eq(v_it->second, dv_it->second);
    ++v_it;
    ++dv_it;
}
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
    META(val);
};
st v = { true };
se.Serialize(v);
st dv;
de.DeSerialize(dv);
assert_eq(v.val, dv.val);
```

```cpp
struct st
{
    bool val;
    int vi;
    float vf;
    string vs;
    char vcs[16];
    META(val, vi, vf, vs, vcs);
};
st v = { true,  13, 2.2f, "this is a test for meta", "hello world" };
se.Serialize(v);
st dv;
de.DeSerialize(dv);
assert_eq(v.val, dv.val);
assert_eq(v.vi, dv.vi);
assert_float_eq(v.vf, dv.vf);
assert_streq(v.vs.c_str(), dv.vs.c_str());
assert_streq(v.vcs, dv.vcs);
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
st v = { true,  13,{ { 2, "name" },{ 9, "test" },{ -1, "age" } }, 2.2f, "this is a test for meta", "hello world", {3, "demo"} };
se.Serialize(v);
st dv;
de.DeSerialize(dv);
assert_eq(v.val, dv.val);
assert_eq(v.vi, dv.vi);
assert_float_eq(v.vf, dv.vf);
assert_streq(v.vs.c_str(), dv.vs.c_str());
assert_streq(v.vcs, dv.vcs);

auto v_it = v.vm.begin();
auto dv_it = dv.vm.begin();
while (v_it != v.vm.end())
{
    assert_eq(v_it->first, dv_it->first);
    assert_streq(v_it->second.c_str(), dv_it->second.c_str());
    ++v_it;
    ++dv_it;
}

assert_eq(v.vp.age, dv.vp.age);
assert_streq(v.vp.name.c_str(), dv.vp.name.c_str());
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