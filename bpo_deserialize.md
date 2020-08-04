# 命令行 序列化

# 使用方法
```cpp
DeSerializer<bpo_deserialize_adapter> de;
options_description op;

template<typename T>
T get_de(const bpo::options_description& op, const char* key, const char* cmd_line)
{
    using value_t = std::decay_t<T>;
    value_t dv;
    de.parse(cmd_line, op);
    de.DeSerialize(dv, key);
    return std::move(dv);
}

op.add_options()
    ("help,h", "show help info");
auto dv = get_de<bool>(op, "help", "-h");
assert_eq(dv, true);
```

# 基础类型
```cpp
op.add_options()
    ("help,h", "show help info");
auto dv = get_de<bool>(op, "help", "-h");
assert_eq(dv, true);
```

```cpp
op.add_options()
    ("test", value<int>(), "show help info");
auto dv = get_de<int>(op, "test", "--test 3");
assert_eq(dv, 3);
```

# 枚举
```cpp
enum class test1
{
    first,
    second,
    thire,
};
REG_ENUM(test1, first, second, thire);

op.add_options()
    ("test", value<int>(), "show help info");
auto dv = get_de<test1>(op, "test", "--test 2");
assert_eq(dv, test1::thire);
```

```cpp
op.add_options()
    ("test", value<std::string>(), "show help info");
de.enum_with_str(true);
auto dv = get_de<test1>(op, "test", "--test thire");
assert_eq(dv, test1::thire);
```

# 区别
不支持结构体的多级嵌套