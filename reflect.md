# 反射
# 宏
目前用于反射机制的有两个宏：
- META
- REG_ENUM

# META
META宏用于struct和class，
使用方法
```cpp
struct person
{
    string name;
    int age;
    META(name, age);
}
```

META宏生成的代码；
```cpp
auto Meta()
{
    return std::make_tuple(std::pair<string, string&>("name", name), std::pair<int ,int&>("age", age));
}

auto Meta() const
{
    return std::make_tuple(std::pair<string, string&>("name", name), std::pair<int ,int&>("age", age));
}
```

Meta的实际用途参考[序列化和反序列化](framework/serialize_and_deserialize)

# REG_ENUM
REG_ENUM宏用于enum
使用方法
```cpp
enum class manager_mode
{
    master,
    slave,
};
REG_ENUM(manager_mode, master, slave);
```

REG_ENUM宏生成的代码：
```cpp
templat<>
struct enum_meta<manager_mode> : public std::true_type
{
    auto operator()()
    {
        return std::make_tuple(std::make_pair("master", manager_mode::master), std::make_pair("slave", manager_mode::slave));
    }
    const char* name() { return "manager_mode"; }
}

...
...
```

实际用途
```cpp
cout << to_string(manager_mode::master) << endl;            //manager_mode::master
cout << to_string(manager_mode::slave) << endl;             //manager_mode::slave
cout << to_string(manager_mode::master, nullptr) << endl;   //master
cout << to_string(manager_mode::slave, nullptr) << endl;    //slave

cout << (int)to_enum<manager_mode>("master") // 0
cout << (int)to_enum<manager_mode>("slave")  // 1

cout << (int)to_enum<manager_mode>("manager_mode::master", true) // 0
cout << (int)to_enum<manager_mode>("manager_mode::slave", true)  // 1
```

# 依赖的技术
- 宏：可变宏参数，宏参数展开
- 模板：可变模板参数，偏特化和全特化

# todo