# 序列化和反序列化

# 实现原理
依赖于META和REG_ENUM宏生成的元数据，对这些元数据遍历，进行序列化和反序列化

# 支持的序列化格式
- [json](framework/json_serialize)，依赖于[rapidjson](http://rapidjson.org/)
- [xml](framework/xml_serialize)，依赖于[boost::property_tree](http://www.boost.org/doc/libs/1_63_0/doc/html/property_tree.html)
- [ini](framework/ini_serialize)，依赖于boost::property_tree
- info，依赖于boost::property_tree
- [二进制](framework/gos_serialize)，依赖于GameObjectStream

# 支持的反序列化格式
- [json](framework/json_deserialize)，依赖于rapid_json
- [xml](framework/xml_deserialize)，依赖于boost::property_tree
- [ini](framework/ini_serialize)，依赖于boost::property_tree
- info，依赖于boost::property_tree
- [二进制](framework/gos_serialize)，依赖于GameObjectStream
- [命令行](framework/bpo_deserialize)，依赖于[boost::program_options](http://www.boost.org/doc/libs/1_63_0/doc/html/program_options.html)

# todo
- 支持csv