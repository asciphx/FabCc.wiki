# Welcome to the FabCc wiki! [[test link]](http://8.129.58.72:8080)  
- c++后端低调装逼高大上web项目v0.9超高清重制版更新，此次升级视窗操作系统中wepoll的电平LT水平触发模式，完美复现了电平ET边缘触发，重新让视窗系统的epoll抽象层再现了linux系统的荣光！解锁大小无上限d视频播放功能。还提供了一个友谊无上限的get_upload接口。如果有多核心云主机服务器，还可以进行合作无上限的8K视频无卡顿播放。
- The c++ backend is low-key and powerful, and the v0.9 ultra-high-definition reset version of the web project is updated. This time, the level LT level trigger mode of wepoll in the Windows operating system is upgraded, which perfectly reproduces the level ET edge trigger. Note that it is a window system The epoll abstraction layer restores the glory of the linux system! Unlock the unlimited size d video playback function. It also provides a get_upload interface with unlimited friendship. If there are multi-core cloud host servers, it is also possible to cooperate with unlimited 8K video playback without stuttering.
- 思想理念是：鱼和熊掌兼得。既要性能又要干净的代码，只有优点没有缺点，编译又快，运行又不慢，迭代便捷，维护却也不怎么困难。
- The idea is: have your cake and eat it too. It requires both performance and clean code. It has only advantages and no disadvantages. It is fast to compile, not slow to run, easy to iterate, and not too difficult to maintain.
- c++经典极简主义web后端项目v1.5版本现已发布！手撸油管后台自媒体服务，支持206分片请求点播跳转，完美播放任何本地视频！  
- The v1.5 version of the C++web backend project has now been released! Hand rub YouTube background Personal media service, which supports 206 requests for on-demand jump, perfectly playing any local video!
- 支持MinGW编译器， cmake -B build -G "MinGW Makefiles"替代 cmake -B build既可。
- Support MinGW compiler, cmake -B build -G "MinGW Makefiles" can replace cmake -B build.
- 2023年12月5日更新，支持了c++11，支持了http客户端，兼容jsonc，模拟现代json，修复了keep-alive保活策略，默认大约是6秒左右，也就是类似于防抖函数，在6秒内执行就延续套接字的时长到6秒，若没有就关闭连接[问你这服务器保活吗？答：保活]。
- Updated on December 5, 2023, supports c++11, supports http client, is compatible with jsonc, simulates modern json, and fixes the keep-alive policy. The default is about 6 seconds, which is similar to preventing If the jitter function is executed within 6 seconds, the socket duration will be extended to 6 seconds. If not, the connection will be closed. [Ask you, does this server keep alive? Answer: Keep alive].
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
  Book b{ "ts", Person{"js",33, Book{ "plus" }, vec<Book>{ {"1", Person { "sb1" }}, {"2", Person { "sb2" }} }} };
  b.person->book = Book{ "rs" };
  Json x; x = b;
```

## from_json
```c++
  Json x = json::parse(R"(
{"name":"ts","person":{"name":"js","age":33,"book":{"name":"ojbk","person":{"name":"fucker","age":0},
"persons":[{"name":"stupid","age":1},{"name":"idoit","age":2},{"name":"bonkers","age":3,"book":{"name":"sb"}}]}}}
)"); Book b = x.get<Book>();
  b.person->book->persons[2].name = "wwzzgg";//set obj proto
```
