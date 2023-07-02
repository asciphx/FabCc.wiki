# Welcome to the FabCc wiki! [[test link]](http://8.129.58.72:8080)  
- 2023年6月26日，发布v1.5超高清8k重置版本！该版本经过长期测试，目前来看完整支持了Gzip压缩功能, 解锁视频的大小超过4GB，支持8K视频播放。
- On June 26, 2023, the v1.5 UHD 8K REMASTERED will be released! This version has been tested for a long time. At present, it fully supports the Gzip compression function, the size of the unlocked video exceeds 4GB, and supports 8K video playback.
- c++经典极简主义web后端项目v1.5版本现已发布！手撸油管后台自媒体服务，支持206分片请求点播跳转，完美播放任何本地视频（现已修复客户端的close_wait异常）！  
- The v1.5 version of the C++web backend project has now been released! Hand rub YouTube background Personal media service, which supports 206 requests for on-demand jump, perfectly playing any local video (Client side close_wait exception is now fixed)!
- 目前对windows支持不太好，因为wepoll不支持边缘触发模式。
- At present, the support for windows is not very good, because wepoll does not support the edge trigger mode.
- 2023年7月3日更新，优化了wepoll的水平触发模式，经过测试，目前没有发现什么bug。并且增加了一个计时功能，可以释放掉一些无用的长连接。
- Updated on July 3, 2023, optimized the level trigger mode of wepoll. After testing, no bugs have been found so far. And a timing function is added, which can release some useless long connections.
- QQ[群]: 1082037157

## OOP
```c++
struct Book;
struct Person;
struct Book {
  box<std::string> name = "Hello, world!";
  box<Person> person; vec<Person> persons;
  REG
};
REGIS(Book, name, person, persons)
struct Person {
  box<std::string> name;
  box<int> age;
  box<Book> book; vec<Book> books;
  REG
};
REGIS(Person, name, age, book, books)
```
## to_json
```c++
  //Write C++ like Object-Oriented Programming
  Book b{ "ts", Person{"js",33, Book{ "plus" }, vec<Book>{ Book{"1", Person { "sb1" }},Book{"2", Person { "sb2" }} }} };
  b.person->book = Book{ "rs" };
  Json x; to_json(x, &b);
```

## from_json
```c++
  Json x; Book b;
  //json::parse
  from_json(x = json::parse(R"(
{"name":"ts","person":{"name":"js","age":33,"book":{"name":"ojbk","person":{"name":"fucker","age":0},
"persons":[{"name":"stupid","age":1},{"name":"idoit","age":2},{"name":"bonkers","age":3,"book":{"name":"sb"}}]}}}
)"), &b);
  b.person->book->persons[2].name = "wwzzgg";//set obj proto
```
