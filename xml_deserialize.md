# xml 反序列化

# 与序列化相比增加的功能
可以通过child或attribute，解析字段值

通过child:
```cpp
struct person
{
    string name;
    int age;
};

person p;

DeSerializer<xml_deserialize_adapter> de;
de.parse("<person><name>test</name><age>20</age></person>");
de.DeSerialize(p, "person");
```

通过attribute
```cpp
struct person
{
    string name;
    int age;
};

person p;

DeSerializer<xml_deserialize_adapter> de;
de.parse(R"(<person name="test" age="10" />)");
de.DeSerialize(p, "person");
```


# 项目实例
通过xml反序列化功能，解析"server_config.xml"文件。

### 定义结构
```cpp
enum class server_unique_id
{
    reserve = 0,
    master = 1,
    slave = 2,
    redis_server = 3,
    db_server = 4,
    login_server = 5,
    res_server = 6,
    lobby_server = 7,
    room_server = 8,
    replay_server = 9,
    gateway_server = 10,
};

REG_ENUM(server_unique_id, master, slave, redis_server,
    db_server, login_server, res_server, lobby_server, room_server,
    replay_server, gateway_server);

struct server_conf
{
    string name;
    string ip;
    uint16_t port;
    string password;
    server_unique_id unique_id;
    uint32_t connect_interval;
    vector<server_unique_id> depends;

    string host_ip;

    META(name, ip, port, password, unique_id, connect_interval, depends);
};
```

### 文件内容
```cpp
<config>
    <server>
        <+ name="LoginServer" ip="localhost" port="10001" password="" connect_interval="2000" unique_id="login_server" />
        <+ name="GatewayServer" ip="localhost" port="11001" password="" connect_interval="2000" unique_id="gateway_server"  >
            <depends>
                <+>login_server</+>
            </depends>
        </+>
        <+ name="RoomServer" ip="localhost" port="12001" password="" connect_interval="2000" unique_id="room_server" />
        <+ name="DBServer" ip="localhost" port="13001" password="" connect_interval="2000" unique_id="db_server" />
        <+ name="ReplayServer" ip="localhost" port="14001" password="" connect_interval="2000" unique_id="replay_server" />
        <+ name="LobbyServer" ip="localhost" port="15001" password="" connect_interval="2000" unique_id="lobby_server" />
        <+ name="RedisServer" ip="192.168.11.217" port="6380" password="" connect_interval="2000" unique_id="redis_server" />
        <+ name="ResServer" ip="101.200.154.144" port="14088" password="" connect_interval="2000" unique_id="res_server" />
    </server>
    <gateway  allow_reconnect_time="150" first_connect_msg_timeout="5000" disconnect_interval="30" />
</config>
```

### 解析
```cpp
DeSerializer<xml_deserialize_adapter> de;
de.parse_file("server_config.xml");

vector<server_conf> server;
de.DeSerialize(server, "config.server");
```


# todo
- 支持通过$()引用其他字段值，类似VS项目文件
- 支持import功能