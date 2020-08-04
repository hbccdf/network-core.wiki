# home

# 框架功能
- [反射](framework/reflect)
- [序列化和反序列化](framework/serialize_and_deserialize)
- [async tcp server](framework/async_tcp_server)
- [async tcp client](framework/async_tcp_client)
- [sync tcp client](framework/sync_tcp_client)
- [router](framework/router)

# 通信格式
- json
- xml
- 基于GameObjectStream的二进制格式
- thrift

# 特性
- 支持设置大端和小端
- 支持混杂通信协议
- 支持自动序列化和反序列化
- 异步调用，支持同步等待，不阻塞其他连接

# todo
- xml的解析增加$()变量引用功能的支持
- xml增加import功能
- 增加csv解析