# Python 高级

## Pyhton3 正则表达式

正则表达式是一个特殊的字符序列，帮助检查一个字符串是否与某种模式匹配。
使用re模块来处理正则表达式。

- re.match(pattern, string, flags=0)
  pattern: 匹配的正则表达式
  string：要匹配的字符串
  flags：可选的标志位，用于修改匹配行为，如：是否区分大小写，多行匹配等。
  从字符串的开头开始匹配，返回匹配对象或 None。
- re.search()：从字符串中任意位置开始匹配，返回匹配对象或 None。
- re.findall()：返回所有非重叠匹配的字符串列表。
- re.sub()：用替换字符串替换匹配的模式，返回新的字符串。
- re.compile()：编译正则表达式，返回正则表达式对象。

## Python CGI 编程

CGI(Common Gateway Interface),通用网关接口,它是一段程序,运行在服务器上如：HTTP服务器，提供同客户端HTML页面的接口。
CGI 本质：Web 服务器收到请求 → 执行 py 脚本 → 把脚本标准输出返回给浏览器

### 网页浏览

1. 使用浏览器访问URL并连接到web服务器。
2. web服务器接收到请求信息后解析URL，并查找访问的文件在服务器上是否存在，如果存在则执行该文件，否则返回404错误。
3. 浏览器从服务器上接收信息，并显示接收到的文件或错误信息

CGI 可以是Python脚本、PERL脚本、SHELL脚本、C或C++程序等。

#### CGI 程序

第一行：#!/usr/bin/env python3
    上方不能有空行、注释
第二行：Content-Type: text/html
    HTTP头部内容，发送给浏览器告诉浏览器文件的内容类型
第三行：空行
    告诉服务器结束头部，开始发送内容

- **HTTP头部**
    包含了请求的元数据，如：请求方法、请求路径、请求版本、请求头等。

    | 头 | 描述 |
    | --- | --- |
    | Content-type | 请求的与实体对应的MIME信息。例如: Content-type:text/html |
    | Expires:Date | 响应过期的日期和时间 |
    | Location: URL | 用来重定向接收方到非请求URL的位置来完成请求或标识新的资源 |
    | Last-modified: Date | 请求资源的最后修改时间 |
    | Content-length: N | 请求的内容长度 |
    | Set-Cookie: String | 设置Http Cookie |

- **CGI环境变量**
  所有的CGI程序都接收以下的环境变量，这些变量在CGI程序中发挥了重要的作用：

  | 变量名 | 描述 |
  | ------ | ---- |
  | CONTENT_TYPE | 这个环境变量的值指示所传递来的信息的MIME类型。目前，环境变量CONTENT_TYPE一般都是：application/x-www-form-urlencoded,他表示数据来自于HTML表单。|
  | CONTENT_LENGTH | 当如果服务器通过 POST 方式与 CGI 程序通信，该环境变量表示可从标准输入（STDIN）中读取的有效数据字节数，读取输入数据时必须使用该变量。|
  | HTTP_COOKIE | 客户机内的 COOKIE 内容。 |
  | HTTP_USER_AGENT | 提供包含了版本数或其他专有数据的客户浏览器信息. |

- **CGI使用Cookie**
Cookie的 设置非常简单，cookie 会在 http 头部单独发送

```python
# 设置cookie
print("Set-Cookie: name=value; expires=Thu, 20 Dec 2023 12:00:00 GMT; path=/")
print("Content-type: text/html")
print()
```

检索cookie信息：

```python
import os
import http.cookies

# 省略其他内容
if 'HTTP_COOKIE' in os.environ:
    cookies_string= os.environ.get('HTTP_COOKIE')
    c= http.cookies.SimpleCookie()
    c.load(cookies_string)

    try:
        data= c['name'].value
        print("cookie data:", data)
    except KeyError:
        print("cookie 没有设置或者已过期")
```

