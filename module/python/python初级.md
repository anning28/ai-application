## Python

### 关键保留字

| 类别 | 关键字      | 说明               |
|----|----------|------------------|
| 逻辑值 | True     | 布尔真              |
|    | False    | 布尔假              |
|    | None     | 表示空值或无值          |
| 逻辑运算 | and      | 逻辑与              |
|    | or       | 逻辑或              |
|    | not      | 逻辑非              |
| 条件控制 | if       | 条件判断语句           |
|    | elif     | 否则如果（elseif缩写）   |
|    | else     | 否则               |
| 循环控制 | for      | 迭代循环             |
|    | while    | 条件循环             |
|    | break    | 跳出循环             |
|    | continue | 跳过当前循环，进入下一次迭代   |
| 异常处理 | try      | 尝试执行代码块          |
|    | except   | 捕获异常             |
|    | finally  | 最终都会执行的代码块       |
|    | raise    | 抛出异常             |
| 函数定义 | def      | 定义函数             |
|    | return   | 返回函数值            |
|    | lambda   | 创建匿名函数           |
| 类与对象 | class    | 定义类              |
|    | del      | 删除对象引用           |
| 模块导入 | import   | 导入模块             |
|    | from     | 从模块导入特定部分        |
|    | as       | 为导入的模块创建别名       |
| 作用域 | global   | 声明全局变量           |
|    | nonlocal | 声明非全局变量（用于嵌套函数）  |
| 异步编程 | async    | 声明异步函数           |
|    | await    | 等待异步操作完成         |
| 其他 | assert   | 断言，用于测试条件是否为真    |
|    | in       | 检查成员关系           |
|    | is       | 检查对象身份（是否是同一个对象） |
|    | pass     | 空语句，用于占位         |
|    | with     | 上下文管理，用于资源管理     |
|    | yield    | 从生成器函数返回值        |

### 注释语句

```python
# 单行注释使用 #
# 多行注释使用 '''或者 """
'''
多行注释内容
注释内容
'''
```

### 行与缩进

python 使用缩进来表示代码块，不需要使用大括号{}

```python
if True:
    print("为真")
else: 
    print("为假")
```

### 多行语句

python中多行语句 使 用 \ 反斜杠连接多行代码

```python
item_one = 1
item_two = 2
item_three = 3
total = item_one + \
        item_two + \
        item_three
print(total) # 输出为 6
```

在 [], {}, 或 () 中的多行语句，不需要使用反斜杠 \，例如：

```python
[item_one, item_two, item_three]
```

### 数字Number类型

python中数字有四种类型：整数、布尔型、浮点数和复数

- int(整数)，只有一种整数类型int，没有python2中的Long
- bool（布尔），如True
- float（浮点数），1.22、3E-2
- complex（复数），复数由实部和虚部组成，形式为 a + bj，其中 a 是实部，b 是虚部，j 表示虚数单位。如 1 + 2j、 1.1 + 2.2j

### 字符串

* Python 中单引号 ' 和双引号 " 使用完全相同。
* 使用三引号(''' 或 """)可以指定一个多行字符串。
* 转义符 \。
* 反斜杠可以用来转义，使用 r 可以让反斜杠不发生转义。 如 r"this is a line with \n" 则 \n 会显示，并不是换行。
* 按字面意义级联字符串，如 "this " "is " "string" 会被自动转换为 this is string。
* 字符串可以用 + 运算符连接在一起，用 * 运算符重复。
* Python 中的字符串有两种索引方式，从左往右以 0 开始，从右往左以 -1 开始。
* Python 中的字符串不能改变。
* Python 没有单独的字符类型，一个字符就是长度为 1 的字符串。
* 字符串切片 str[start:end]，其中 starZZ

### print输出

print 默认输出是换行的，如果要实现不换行需要在变量末尾加上 end=""：

### 导入import 和 from...import

在 python 用 import 或者 from...import 来导入相应的模块。

将整个模块(somemodule)导入，格式为： import somemodule

从某个模块中导入某个函数,格式为： from somemodule import somefunction

从某个模块中导入多个函数,格式为： from somemodule import firstfunc, secondfunc, thirdfunc

将某个模块中的全部函数导入，格式为： from somemodule import *

### 标准数据类型

下面四种类型不可变

- Number 数字
- String 字符串
- Boolean 布尔值
- List 列表
下面三种类型可变
- Tuple 元组
- Set 集合
- Dictionary 字典
  
#### Number数字

Python3 支持init、float、bool、complex（复数），分别对应整数、浮点数、布尔值、复数。
可以使用type()函数查看变量的类型,格式为：type(变量名)
还建议使用 isinstance() 函数来检查变量是否是某个类型的实例。使用格式为：isinstance(变量名, 类型)
在Python3中，bool是int的子类，True和False可以和数字相加，True == 1, False == 0

**数学函数**

| 函数 | 返回值描述 |
| --- | --- |
| abs(x) | 返回一个数的绝对值，如abs(-10)返回10 |
| ceil(x) | 返回一个数的上整取整,如ceil(3.2)返回4 |
| comp(x, y) | 如果x<y,返回-1,如果x>y,返回1,如果x=y,返回0，python3废弃 |
| exp(x) | 返回e的x次幂，如exp(2)返回7.389056098930652 |
| fabs(x) | 返回一个数的绝对值的浮点数值，如fabs(-10)返回10.0 |
| floor(x) | 返回一个数的下整取整,如floor(3.2)返回3 |
| max(x, y) | 返回给定参数的最大值 |
| min(x, y) | 返回给定参数的最小值 |
| modf(x) | 返回一个数的整数部分和小数部分，整数部分以浮点数表示 |

#### String字符串

字符串使用 “ 或 ' 表示, 可以包含任何字符，包括换行符、制表符、回车符等。

#### f-string

python3.6 新增的字符串格式化方式，使用 f-string 格式化字符串。之前习惯使用 % 格式化字符串，现在可以使用 f-string 格式化字符串。

```python
name = "张三"
age = 18
print(f"姓名：{name}，年龄：{age}")
>>> '姓名：张三，年龄：18'
```

```python
name = "张三"
'Hello %s' % name
>>> 'Hello 张三'
```

#### List列表

- 列表可以完成大多数集合类的数据结构实现。列表中元素的类型可以不相同，它支持数字、字符串，甚至可以包含列表（即嵌套列表）。
- 列表写在方括号 [] 之间，用逗号分隔开的元素列表。
- 和和字符串一样，列表同样可以被索引和截取，列表被截取后返回一个包含所需元素的新列表。
- 列表中的元素是可变的，可以被修改、添加或删除。
- 列表中， 加号+ 是列表连接运算符，返回一个新的列表；星号* 是列表重复运算符，将该列表打印两次
- 访问列表中的值从0开始；最后一位是-1，前一位-2，以此类推

##### 更新列表

- 列表中的元素可以被修改、添加或删除。
- 使用append()方法添加元素到列表末尾。

##### 删除列表元素

- 使用remove()方法删除列表中的元素。
- 使用del语句删除列表中的元素。

##### Python 列表中的函数&方法

| 函数 | 返回值描述 |
| --- | --- |
| len(list) | 返回列表list的元素个数 |
| max(list) | 返回列表list的最大值 |
| min(list) | 返回列表list的最小值 |
| sum(list) | 返回列表list中所有元素的总和 |
| sorted(x) | 返回一个排序后的列表，原列表不变 |
| reverse(x) | 将列表x的元素顺序反转，返回None |
| list(x) | 将元祖x转换为列表 |

| 方法 | 返回值描述 |
| --- | --- |
| list.append(x) | 将一个元素添加到列表的末尾 |
| list.count(x) | 返回列表中元素x出现的次数 |
| list.extend(x) | 将列表x中的元素添加到列表list的末尾(用新列表扩展原来的列表) |
| list.index(x) | 找到某个值第一个匹配项目的索引位置 |
| list.insert(i, x) | 在索引i位置插入元素x |
| list.pop() | 删除列表的最后一个元素，并返回该元素的值 |
| list.remove(x) | 删除列表中第一个匹配的元素 |
| list.reverse() | 将列表的元素顺序反转，返回None |
| list.sort() | 对列表进行排序，返回None |
| list.clear() | 清除列表中的所有元素，返回None |
| list.copy() | 返回一个新列表list的浅拷贝， |

#### Tuple元组

- 元组是另一个数据类型，类似于 List（列表）。
- 但是元组是不可变的，不能被修改、添加或删除元素。
- 元祖元素写在括号 () 之间，用逗号分隔开的元素列表。
- 当元祖之包含一个元素时，需要在元素后添加逗号，例如：(1,)否则括号会被当作运算符使用

#### Set集合

- Python 中的集合（Set）是一种无序、可变的数据类型，用于存储唯一的元素。
- 集合中的元素不会重复，并且可以进行交集、并集、差集等常见的集合操作。
- 在 Python 中，集合使用大括号 {} 表示，元素之间用逗号 , 分隔。也可以使用 set() 函数创建集合。
- 创建一个空集合，需要使用 set() 函数，因为空括号 {} 表示一个字典。

#### Dictionary字典

- 字典是 Python 中的一种可变、无序的数据类型，用于存储键值对（key-value pairs）。
- 字典中的键必须是唯一的，不能重复。
- 字典中的值可以是任意类型，包括其他字典、列表、元组等。
- 字典的键和值之间用冒号 : 分隔，键值对之间用逗号 , 分隔。
- 字典在大括号 {} 中，例如：{'name': '张三', 'age': 18}。
- 字典的键和值都可以是任意类型，包括其他字典、列表、元组等。

##### 创建空字典

```python
empty_dict = {}
```

使用 dict() 函数创建字典。

```python
empty_dict = dict()
```

### Python3 数据类型转换

Python3 数据类型转换分为显式转换和隐式转换。

- 显式转换：使用函数将一个数据类型转换为另一个数据类型。
- 隐式转换：Python 会自动将一个数据类型转换为另一个数据类型。

#### 隐式类型转换

隐式类型转换中，Python会自动将一个数据类型转换为另一个数据类型。

- 整数可以自动转换为浮点数
- 浮点数可以自动转换为整数
- 字符串可以自动转换为数字
- 布尔值可以自动转换为数字

#### 显式类型转换

显式类型转换中，使用函数将一个数据类型转换为另一个数据类型。

- int()：将字符串转换为整数
- float()：将字符串转换为浮点数
- str()：将数字转换为字符串
- bool()：将数字转换为布尔值
- complex()：将字符串转换为复数
- 其他函数：如 abs()、pow() 等

### Docstring 文档字符串

Python的Docstring 是一种特殊的注释，用于为函数、类、模块等添加文档说明。
可以通过 help() 函数查看文档字符串。

- 格式为：help(对象名)

Docstring使用__doc__属性来访问。

```python
def my_function():
    """这是一个函数"""
    pass
```

获取文档字符串：

```python
print(my_function.__doc__)
# 输出：这是一个函数
```

#### 使用inspect模块提取文档

Python提供了inspect模块，用于获取对象的文档字符串。

```python
import inspect
```

获取文档字符串：

```python
print(inspect.getdoc(my_function))
# 输出：这是一个函数
```

### Python3 运算符

a = 10, b= 20
**算数运算符**

| 运算符 | 说明 | 示例 |
| --- | --- | --- |
| + | 加法 | a + b 输出结果30 |
| - | 减法 | a - b 输出结果-10 |
| * | 乘法 | a * b 输出结果200 |
| / | 除法 | a / b 输出结果0.5 |
| ** | 幂 | a ** b 输出结果1000000 |
| // | 取整除法 | b // a 输出结果2 |
| % | 取余 | b % a 输出结果0 |

**比较运算符**

| 运算符 | 说明 | 示例 |
| --- | --- | --- |
| == | 等于 | a == b 输出结果False |
| != | 不等于 | a != b 输出结果True |
| > | 大于 | a > b 输出结果False |
| >= | 大于等于 | a >= b 输出结果False |
| < | 小于 | a < b 输出结果True |
| <= | 小于等于 | a <= b 输出结果True |

**赋值运算符**

| 运算符 | 说明 | 示例 |
| --- | --- | --- |
| = | 赋值 | a = b 输出结果a=20 |
| += | 加法赋值 | a += b 输出结果a=30 |
| -= | 减法赋值 | a -= b 输出结果a=-10 |
| *= | 乘法赋值 | a *= b 输出结果a=200 |
| /= | 除法赋值 | a /= b 输出结果a=0.5
| %= | 取余赋值 | a %= b 输出结果a=10 |
| **= | 幂赋值 | a **= b 输出结果a=1000000 |
| := | 海象运算符 | a := b 输出结果a=20 |

**位运算符**

按位运算是吧数字看作二进制来计算的。
以a位60，b为13，二进制格式为：a= 0011 1100, b= 0000 1101

| 运算符 | 说明 | 示例 |
| --- | --- | --- |
| & | 按位与：参与运算的两个值，如果两个相应位都是1，则该位的结果是1，否则是0 | a & b 输出结果12，二进制解释：0000 1100 |
| \| | 按位或：参与运算的两个值，如果至少有一个相应位是1，则该位的结果是1，否则是0 | a \| b 输出结果61，二进制解释：0011 1101 |
| ^ | 按位异或：当两对应位相异时，结果为1，否则为0。 | a ^ b 输出结果49，二进制解释：0011 0001 |
| ~ | 按位取反：对二进制位取反，结果为1变0，0变1 | ~a 输出结果-61，二进制解释：1100 0011 |
| << | 左移：将二进制位向左移动指定的位数，空位用0填充 | a << 2 输出结果240，二进制解释：1111 0000 |
| >> | 右移：将二进制位向右移动指定的位数，空位用0填充 | a >> 2 输出结果15，二进制解释：0000 1111 |

**逻辑运算符**

| 运算符 | 说明 | 示例 |
| --- | --- | --- |
| and | 逻辑与: x and y，如果x为False，返回x的值，否则返回y的值。 | a and b 输出结果20 |
| or | 逻辑或: x or y，如果x为True，返回x的值，否则返回y的值。 | a or b 输出结果20 |
| not | 逻辑非 | not a 输出结果False |

**成员匀运算符**

| 运算符 | 说明 | 示例 |
| --- | --- | --- |
| in | 如果在指定的序列中找到值返回True，否则返回False | x in y，如果x是y的元素，则返回True，否则返回False |
| not in | 如果未在指定的序列中未找到该值返回True，否则返回False | x not in y，如果x不是y的元素，则返回True，否则返回False |

**身份运算符**

| 运算符 | 说明 | 示例 |
| --- | --- | --- |
| is | is是判断两个标识符是否指向同一个对象的运算符。 | x is y，如果x和y是同一个对象，则返回True，否则返回False |
| is not | is not是判断两个标识符是否指向不同的对象的运算符。 | x is not y，如果x和y不是同一个对象，则返回True，否则返回False |

### Python3条件控制

Python3 条件控制是通过一条或多条语句的执行结果（True或False）来判断是否执行该语句。

#### match...case

Python3 引入了 match...case 语句，用于根据表达式的值执行不同的代码块。（类似于switch...case）
case _: 作为兜底，匹配一切

```python
def http_error(status):
    match status:
        case 404:
            return "Not Found"
        case 500:
            return "Internal Server Error"
        case _:
            return "Unknown Error"
```

### Python3 循环语句

循环控制关键字和方法

| 关键字 | 说明 | 说明 |
| --- | --- | --- |
| for | 用于遍历序列（如列表、元组、字符串等）中的每个元素。 | for item in sequence: print(item) |
| while | 用于在满足条件时重复执行代码块。 | while condition: print("Hello, World!") |
| break | 用于跳出当前循环。 | break |
| continue | 用于跳过当前循环迭代，继续执行下一次迭代。 | continue |
| pass | 用于占位符，用于在代码中保留 future 的代码。 | pass |
| range() | 用于生成一个整数序列，常与for循环结合使用。 | range(0, 5) |
| enumerate() | 遍历时同时获取索引和值，返回一个元组序列。 | enumerate(sequence) |

#### 关于range()的使用

range(start, stop, step)： 生成一个从start开始，到stop结束，步长为step的整数序列。
使用场景：

- 循环固定次数
  ```python
  for i in range(5):
      print(i)
  ```
  输出结果：0 1 2 3 4
- 根据索引访问列表
```python
fruits = ['apple', 'banana', 'cherry']
for i in range(len(fruits)):
    print(fruits[i])
```
输出结果：apple banana cherry
- 矩阵循环
```python
for i in range(3):
    for j in range(3):
        print(i, j)
```
输出结果：'0 0' '0 1' '0 2' '1 0' '1 1' '1 2' '2 0' '2 1' '2 2'
- 控制步长
```python
for i in range(0, 101, 10):
    print(i)
```
输出结果：0 10 20 30 40 50 60 70 80 90 100

#### 关于enumerate的使用

enumerate(iterable, start=0)： （iterable可迭代对象，start索引起始值）用于遍历序列，同时获取索引和值。
使用场景：
- 需要使用索引和值
  ```python
  for i, item in enumerate(fruits):
      print(i, item)
  ```
  输出结果：0 apple 1 cherry
- 修改列表元素
    ```python
    for i, item in enumerate(fruits):
        if item == 'banana':
            fruits[i] = 'orange'
    print(fruits)
    ```
    输出结果：apple orange cherry
- 打印日志
```python
lines = ["第一行", "第二行", "第三行"]

for line_no, line in enumerate(lines, start=1):
    print(f"{line_no}: {line}")
```

### Python 推导式

Python推导式是一种独特的数据处理方式，可以从一个数据序列构建另一个新的数据序列。
Python推导式是一种强大且简洁的语法，适用于生成字典、列表
集合和生成器。

#### Pyhton 列表推导式

[表达式 for 变量 in 列表]
或者
[表达式 for 变量 in 列表 if 条件]

```python 过滤掉长度小于3的字符串
names = ['Bob', 'jack', 'James', 'Smith', 'An']
new_names= [name.upper() for name in names if len(name) > 3]
print(new_names)
```

输出结果：['JAMES', 'SMITH']

#### 字典推导式

[key_expr: value_expr for value in collection]

```python 使用字符串及其长度创建字典
listdemo= ['Google', 'Runoob', 'Taobao']
# 将列表中各字符串值为键，字符串的长度作为值，组成键值对
newdic= {key: len(key) for key in listdemo}
print(newdic)
```

输出结果：{'Google': 6, 'Runoob': 6, 'Taobao': 8}

#### 集合推导式

{express for item in Sequence}

```python 计算数字1，2，3的平方
setnew= {i**2 for i in range(1, 4)}
print(setnew)
```

输出结果：{1, 4, 9}

#### 元祖推导式

(express for item in Sequence)

### Python3 迭代器和生成器

#### 迭代器

迭代是python最强大的功能之一，是访问集合元素的一种方式。
迭代器是一个可以记住遍历位置的对象。
迭代器对象从结婚的第一个元素开始访问，直到所有的元素被访问结束，迭代器对象会自动停止，迭代器只能往前不会后退。
迭代器有两个基本方法：iter() 和 next()

```python
list=[1,2,3]
it= iter(list) # 创建迭代器对象
print(next(it)) # 输出迭代器的下一个元素
print(next(it)) # 输出迭代器的下一个元素
print(next(it)) # 
```

#### 生成器

在Python中，使用了yield的函数被称为生成器（generator）
yield是一个关键字，用于定义生成器函数，生成器函数是一个特殊的函数，可以在迭代过程中过逐步产生值，而不是一次性返回所有值。
跟普通函数不同的是，生成器是一个返回迭代器的函数，只能用于迭代操作，更简单点理解生成器就是一个迭代器。

当在生成器函数中使用 yield 语句时，函数的执行将会暂停，并将 yield 后面的表达式作为当前迭代的值返回。

然后，每次调用生成器的 next() 方法或使用 for 循环进行迭代时，函数会从上次暂停的地方继续执行，直到再次遇到 yield 语句。这样，生成器函数可以逐步产生值，而不需要一次性计算并返回所有结果。

调用一个生成器函数，返回的是一个迭代器对象。

```python 使用yield实现斐波那契数列
import sys
def fibonacci(n): # 生成器函数
    a,b,counter= 0, 1, 0
    while True:
        if(counter> n):
            return
        yield a
        a, b= b, a+b
        counter+= 1
f= fibonacci(10) # f 是一个迭代器，由生成器返回生成

while True:
    try:
        print(next(f), end=',')
    except StopIteration:
        sys.exit()
```

### Python with关键字

在Python中，with关键字为我们提供了一种优雅的方式来处理文件操作、数据库连接等需要明确释放资源的场景。
with是python的关键字，用于上下文管理协议(Context Management Protocal)
with语法：

```python
with expression [as variable]:
    #代码块
```

- expression 返回一个支持上下文管理协议的对象
- as avariable 可选，用于将表达式结果赋值给变量
- 代码执行完成，自动调用清理方法

#### 传统的资源管理

```python
file = open('example.txt', 'r')
try:
    content = file.read()
    # 处理文件内容
finally:
    file.close()
```

#### 使用with关键字的资源管理

```python
with open('example.txt', 'r') as file:
    content = file.read()
    # 处理文件内容
    # 文件已自动关闭
```

#### with语句的工作原理

with语句背后是 Python 的上下文管理协议，该协议要求对象实现两个方法：

- \__enter__()： 进入上下文时调用，返回值赋给as 后的变量
- \__exit__()：退出上下文时调用，处理清理工作

执行流程：
![with执行流程](../../asserts/imgs/python/with_workflow.png)

#### with的应用场景

1. 文件操作

```python
with open('input.txt', 'r') as infile, open('output.txt', 'w') as outfile:
    # 同时打开多个文件，执行文件写入操作
    content = infile.read()
    outfile.write(content.upper())
```

2. 数据库连接

```python
with sqlite3.connect('database.db') as conn:
    cursor = conn.cursor()
    cursor.execute("SELECT * FROM users")
    result = cursor.fetchall()
    # 连接自动关闭
```

3. 线程锁

```python
    import threading
    lock= threading.Lock()

    with lock:
        # 临界区代码
        print('这段代码是线程安全的')
```

4. 临时修改系统状态

```python
    import decimal

    with decimal.localcontext() as ctx:
        ctx.prec=42 # 临时设置高精度
        # 执行高精度计算
    # 精度恢复原来设置
```

### Python3 函数

函数是组织好的，可重复使用，用来实现单一或相关联功能的代码段。
函数可以提高应用的模块性，和代码的重复利用率。

#### 定义函数

- 函数代码块以**def** 关键词开头，后接函数标识符名称和圆括号()
- 任何传入参数和自变量放入括号之间，括号之间可以用于定义参数
- 函数的第一行语句可以是一个文档字符串，用于描述函数的功能和参数的含义
- 函数内容以:开头，并且缩进
- return[表达式] 结束函数，选星星的返回一个值给调用方，不带表达式的return相当于返回None

#### 语法

```python
def function_name([parameters]):
    # 函数体
    return [expression]
```

#### 参数类型

1. 必须参数
    必须参数以正确的顺序传入。调用时的数量和声明时一样。

```python
def printme(str):
    "打印任何传入的字符串"
    print(str)
    return

# 调用printme时，必须传入一个字符串参数，都则会报错
printme("hello world")
```

2. 关键字参数
    关键字参数以参数名=参数值的形式传入。调用时可以以任意顺序传入。

    ```python
    def printme(str, age):
        "打印任何传入的字符串"
        print(str)
        print(age)
        return

    # 调用printme时，可以以任意顺序传入参数
    printme(age=20, str="hello world")
    ```

3. 默认参数
    默认参数在函数定义时指定默认值。调用时可以不传入该参数，也可以传入自定义值。

4. 不定长参数
    不定长参数可以传入任意数量的参数。调用时可以传入0个或多个参数。

    ```python
    def printme(arg1, *args):
        "打印任何传入的参数"
        for i in args:
            print(i)
        return
    ```

    还有一种是带两个星号的参数，用于传入一个字典。

#### 匿名函数

python 使用lambda来创建匿名函数。

```python
lambda [arg1 [,arg2,.....argn]]:expression
```

### Python 装饰器

decorator是Python中的高级功能，用于在 **不改变原函数代码的前提下，动态扩展函数或类的功能**
本质上，装饰器是一个函数，接受一个函数作为参数，返回一个新的函数。

装饰器通过 @decorator_name 语法应用在函数或方法定义之前。
Python 提供了一些内置的装饰器，比如：@staticmethod,@classmethod

**常见应用场景：**

- 日志记录： 记录函数调用信息、参数和返回值
- 性能统计：统计函数执行时间
- 权限控制：限制函数访问权限
- 缓存：缓存函数结果，提高性能

**基本语法**：

```python
# 本质就是：用一个函数包装另一个函数
@decorator_name
def decorator_function(original_function):
    def wrapper(*args, **kwargs):
        # 调用前
        print("执行前")

        result = original_function(*args, **kwargs)

        # 调用后
        print("执行后")

        return result
    return wrapper

@decorator_function
def target_function():
    print("原函数执行")
```

### Python3 数据结构

列表是可变的，可以修改列表中的元素。
字符串、元组是不可变的。

| 方法 | 描述 |
| --- | --- |
| list.append(x) | 在列表末尾添加一个元素 |
| list.extend(L) | 在列表末尾添加多个元素 |
| list.insert(i, x) | 在列表指定位置插入一个元素, i是准备插入到其前面的元素的索引 |
| list.remove(x) | 删除列表中第一个匹配的元素，如果没有这样的元素，会报错 |
| list.pop([i]) | 删除列表末尾的元素，i是可选的索引，默认是-1，即删除最后一个元素 |
| list.clear() | 清空列表,等于del a[:] |
| list.index(x) | 返回列表中第一个匹配元素的索引，如果没有这样的元素，会报错 |
| list.count(x) | 返回列表中元素x的出现次数 |
| list.sort() | 对列表进行排序，默认是升序排序 |
| list.reverse() | 对列表进行反转 |
| list.copy() | 返回列表的一个浅拷贝 |

### Python 模块

模块的作用：

1. 代码复用：将常用的功能封装到模块中，可以在多个程序中复用
2. 命名空间管理：模块可以避免名称冲突，每个模块都有自己的命名空间，不会影响其他模块的命名空间。
3. 代码组织：将代码按不同的功能划分到不同的模块中，程序结构清晰

#### Python __name__ 和 __main__

在Python中，__name__ __main__是两个与模块和脚本执行相关的特殊变量。

**__name__**

__name__ 是一个内置变量，用于标识当前模块的名称。
__name__ 的值取决于模块是如何被使用的：
当模块作为主程序执行时，__name__ 的值是 "__main__"。
当模块作为其他模块导入时，__name__ 的值是模块的文件名（不包含.py后缀）。

**__main__**

__main__ 是一个特殊字符串，用于表示当前模块是作为主程序运行的。
__main__ 通常与 __name__ 一起使用，来判断当前模块是否是主程序。

```python
if __name__ == "__main__":
    # 这里的代码只有在模块作为主程序运行时才会执行
    main()
```

### Python3 输入和输出

**输出格式美化**
python 的两种输出值的方式：表达式语句 和 print() 函数。
第三种方式是使用文件对象的 write() 方法，标准输出文件可以用 sys.stdout 引用。

如果你希望输出的形式更加多样，可以使用 str.format() 函数来格式化输出值。

如果你希望将输出的值转成字符串，可以使用 repr() 或 str() 函数来实现。

str()： 函数返回一个用户易读的表达形式。
repr()： 产生一个解释器易读的表达形式。

**读取键盘输入**
python 提供了input()内置函数 从标准输入读入一行文本，默认的标准输入是键盘。

```python
name = input("请输入姓名：")
age = int(input("请输入年龄："))
```

**读和写文件**
python中，文件操作通过open()函数来实现。该函数会返回一个文件对象(file object)，用于后续的读取或写入操作。

```python
open(filename, mode)
```

| mode | 描述 |
| --- | --- |
| r | 只读方式打开文件（默认模式），文件必须存在，文件指针位于开头。 |
| rb | 以二进制格式只读打开文件（如图片、视频等），文件指针位于开头 |
| r+ | 以读写方式打开文件，文件必须存在，文件指针位于开头。 |
| w | 只写方式打开文件。如果文件存在会被清空；不存在则创建新文件。 |
| wb | 以二进制格式只写打开文件（如图片、视频等），文件指针位于开头 |
| w+ | 读写方式打开文件。如果文件存在会被清空；不存在则创建新文件。 |
| a | 追加方式打开文件。如果文件存在，写入内容会追加到末尾；不存在则创建新文件 |
| ab | 以二进制格式追加写入文件，写入内容会追加到末尾；不存在则创建新文件。 |
| a+ | 以读写方式打开文件。如果文件存在，写入内容会追加到末尾；不存在则创建新文件。 |
| ab+ | 以二进制格式读写打开文件，文件指针默认在末尾；不存在则创建新文件。 |

![文件模式](../../asserts/imgs/python/file_operation.svg)

**文件对象的方法**
假设一个文件对象f，以下方法可以调用：

f.read()
为了读取一个文件的内容，调用 f.read(size), 这将读取一定数目的数据, 然后作为字符串或字节对象返回。size 可选，size被忽略时返回所有内容。

f.readline()
为了读取一个文件的一行，调用 f.readline(), 这将读取一行内容，然后作为字符串或字节对象返回。如果文件已到末尾，返回空字符串。

f.readlines()
为了读取一个文件的所有行，调用 f.readlines(), 这将返回一个列表，列表中的每个元素是一个字符串或字节对象，代表文件的一的一行内容。
如果设置了sizehint，则返回指定长度的行，以减少内存占用。
使用for循环的方式获取行内容

```python

# 打开一个文件
f = open("/tmp/foo.txt", "r")

for line in f:
    print(line, end='')

# 关闭打开的文件
f.close()
```

f.write()
f.write(string) 将 string 写入到文件中, 然后返回写入的字符数量。

f.tell()
f.tell() 用于返回文件当前的读/写位置（即文件指针的位置）。文件指针表示从文件开头开始的字节数偏移量。f.tell() 返回一个整数，表示文件指针的当前位置。

f.seek()
如果要改变文件指针当前的位置, 可以使用 f.seek(offset, from_what) 函数。
f.seek(offset, whence) 用于移动文件指针到指定位置。

f.close()
在文本文件中 (那些打开文件的模式下没有 b 的), 只会相对于文件起始位置进行定位。

**pickle 模块**
python的pickle模块实现了基本的数据序列和反序列化。
通过pickle模块的序列化操作我们能够将程序中运行的对象信息保存到文件中去，永久存储。
通过pickle模块的反序列化操作，我们能够从文件中创建上一次程序保存的对象。

### Python3 File 文件方法

**open() 方法**
Python open() 方法用于打开一个文件，并返回文件对象。
在对文件进行处理过程都需要使用到这个函数，如果该文件无法被打开，会抛出 OSError。
注意：使用 open() 方法一定要保证关闭文件对象，即调用 close() 方法。
open() 函数常用形式是接收两个参数：文件名(file)和模式(mode)。

### Python3 OS 文件/目录方法

os 模块是 Python 标准库中的一个重要模块，它**提供了与操作系统交互的功能**。

通过 os 模块，你可以执行文件操作、目录操作、环境变量管理、进程管理等任务。

os 模块是跨平台的，这意味着你可以在不同的操作系统（如 Windows、Linux、macOS）上使用相同的代码。

在使用 os 模块之前，你需要先导入它。导入 os 模块的代码如下：

```python
import os
```

#### os 常用功能

1. **获取当前工作目录**

os.getcwd() 方法用于获取当前工作目录的路径。当前工作目录是脚本运行时所在的目录。

```python
current_dir = os.getcwd()
print(current_dir)
```

2. **改变当前工作目录**
os.chdir(path) 方法用于改变当前工作目录到指定的路径。

```python
os.chdir("/tmp")
```

3. **获取目录列表**

os.listdir(path) 方法用于获取指定目录下的所有文件和子目录的列表。如果不提供path参数，则默认列出当前工作目录的内容

```python
files = os.listdir("/")
print(files)
```g

4. **创建目录**
os.mkdir() 方法用于创建一个新的目录。如果目录已存在，会抛出 FileExistsError

```python
os.mkdir("new_dir")
```

5. **删除目录**
os.rmdir() 方法用于删除一个空目录。如果目录不为空，会抛出 OSError

```python
os.rmdir("new_dir")
```

6. **删除文件**
os.remove() 方法用于删除一个文件。如果文件不存在，会抛出 FileNotFoundError

```python
os.remove("new_file")
```

7. **重命名文件或目录**
os.rename(src, dst) 方法用于重命名一个文件或目录。src是原始路径，dst是新路径。

```python
os.rename("old_name", "new_name")
```

8. **获取环境变量**
   os.getenv(key) 方法用于获取指定环境变量的值。如果环境变量不存在，会返回 None。

```python
env_var = os.getenv("PATH")
print(env_var)
```

9. **执行系统命令**
    os.system(command) 方法用于执行指定的系统命令。命令执行结果会返回在控制台。

```python
os.system("ls -l")
```

### Python3 面向对象

Python 设计之初就已经是一门面向对象的语言。

#### 面向对象

- 类(Class): 用来描述具有相同的属性和方法的对象的集合。它定义了该集合中每个对象所共有的属性和方法。对象是类的实例。
- 方法：类中定义的函数。
- 类变量：类变量在整个实例化的对象中是公用的。类变量定义在类中且在函数体之外。类变量通常不作为实例变量使用。
- 数据成员：类变量或者实例变量用于处理类及其实例对象的相关的数据。
- 方法重写：如果从父类继承的方法不能满足子类的需求，可以对其进行改写，这个过程叫方法的覆盖（override），也称为方法的重写。
- 局部变量：定义在方法中的变量，只作用于当前实例的类。
- 实例变量：在类的声明中，属性是用变量来表示的，这种变量就称为实例变量，实例变量就是一个用 self 修饰的变量。
- 继承：即一个派生类（derived class）继承基类（base class）的字段和方法。继承也允许把一个派生类的对象作为一个基类对象对待。例如，有这样一个设计：一个Dog类型的对象派生自Animal类，这是模拟"是一个（is-a）"关系（例图，Dog是一个Animal）。
- 实例化：创建一个类的实例，类的具体对象。
- 对象：通过类定义的数据结构实例。对象包括两个数据成员（类变量和实例变量）和方法。

#### 类定义

```python
class ClassName:
    # 类体
    pass
```

#### 类对象

类对象支持两种操作：属性引用和实例化。
属性引用：通过类对象可以引用类的属性。
实例化：通过类对象可以实例化出类的实例对象。

类有一个 \__init__() 方法(构造方法)，用于初始化实例对象，在类实例化时自动调用。

```python
class Person:
    def __init__(self, name, age):
        self.name = name
        self.age = age
```

#### 类的方法

在类的内部，使用 def 关键字来定义一个方法，与一般函数定义不同，类方法必须包含参数 self, 且为第一个参数，self 代表的是类的实例。

```python
#!/usr/bin/python3
 
#类定义
class people:
    #定义基本属性
    name = ''
    age = 0
    #定义私有属性,私有属性在类外部无法直接进行访问
    __weight = 0
    #定义构造方法
    def __init__(self,n,a,w):
        self.name = n
        self.age = a
        self.__weight = w
    def speak(self):
        print("%s 说: 我 %d 岁。" %(self.name,self.age))
 
# 实例化类
p = people('runoob',10,30)
p.speak()
# 以上内容输出：runoob 说: 我 10 岁。
```

#### 继承

Python 同样支持类的继承，如果一种语言不支持继承，类就没有什么意义。派生类的定义如下所示:

```python
class DerivedClassName(BaseClassName):
    <statement-1>
    .
    .
    .
    <statement-N>
```

子类会继承父类的属性和方法

```python
#类定义
class people:
    #定义基本属性
    name = ''
    age = 0
    #定义私有属性,私有属性在类外部无法直接进行访问
    __weight = 0
    #定义构造方法
    def __init__(self,n,a,w):
        self.name = n
        self.age = a
        self.__weight = w
    def speak(self):
        print("%s 说: 我 %d 岁。" %(self.name,self.age))
 
#单继承示例
class student(people):
    grade = ''
    def __init__(self,n,a,w,g):
        #调用父类的构函
        people.__init__(self,n,a,w)
        self.grade = g
    #覆写父类的方法
    def speak(self):
        print("%s 说: 我 %d 岁了，我在读 %d 年级"%(self.name,self.age,self.grade))
 
 
 
s = student('ken',10,60,3)
s.speak()
# 以上内容输出：ken 说: 我 10 岁了，我在读 3 年级
```

### Python3 命名空间和作用域

### Python 虚拟环境的创建（venv）

虚拟环境是一个独立的 Python 运行空间，拥有自己的解释器、安装包和配置，与系统全局环境完全隔离。

Python 虚拟环境（Virtual Environment）是一个独立的 Python 运行环境，它允许你在同一台机器上为不同的项目创建隔离的 Python 环境。

不同项目可以在各自的虚拟环境中并行运行，互不干扰。

#### 为什么需要虚拟环境？

- 项目隔离：不同项目可使用不同版本的 Python 和第三方库
- 避免污染：安装的包只影响当前环境，不污染全局 Python
- 依赖可控：通过 requirements.txt 精确记录和复现环境
- 安全测试：可以放心升级或试用新包，不影响其他项目

#### 虚拟环境使用流程

创建环境（python -m venv） -> 激活环境（source activate） -> 安装依赖（pip install） -> 开发运行（python/test）-> 停用（deactivate）
激活期间：pip python 命令均指向虚拟环境中的版本，不影响全局

### Python 类型注解

类型注解（Type Hints）明确地指出变量、函数参数和返回值应该是什么类型（ts）

- **提高代码可读性**：通过注解，代码更清晰，更符合 Python 的类型系统。
- **便于静态检查**：在代码运行前，通过工具发现潜在的类型错误。
- **增强 IDE 支持**：如自动补全、类型提示等，提高开发效率。 

#### 复杂类型注解

使用 Python 的typing 模块来定义复杂的类型注解。

- **列表、字典等容器类型**

  ```python
  from typing import List, Dict, Tuple, Set
  # 列表注解 只包含整数的列表
  numbers_list: List[int] = [1, 2, 3, 4, 5]
  # 字典注解 只包含字符串键和整数值的字典
  student_scores: Dict[str, int] = {"Alice": 95, "Bob": 88}
  # 元组注解 包含整数、字符串和布尔值的元组
  person_info: Tuple[int, str, bool] = (18, "Alice", True)
  # 集合注解 包含整数的集合，不允许重复元素
  unique_ids: Set[int] = {1, 2, 3, 4, 5}
  ```

- **可选类型**
    当值可能是某种类型或者None时使用：

    ```python
    from typing import Optional
    # 可选类型 可能是整数或None
    maybe_int: Optional[int] = 10
    ```

- **联合类型**
    当值可能是多种类型时使用：

    ```python
    from typing import Union
    # 联合类型 可能是整数或字符串
    maybe_int_or_str: Union[int, str] = 10
    ```

#### 类型检查

Mypy 是一个静态类型检查工具，用于检查 Python 代码的类型注解是否正确。

```python
pip install mypy
```

```bash
mypy your_script.py
```

### Python3 标准库

Python 标准库是 Python 自带的一组模块和包，提供了丰富的功能，涵盖了文件操作、数据处理、网络通信、数据库操作、数学计算等各个方面。

- os 模块：提供与操作系统交互的函数，如文件路径操作、环境变量访问等。
- sys 模块：提供与 Python 解释器交互的函数，如获取命令行参数、设置解释器选项等。
- time 模块：提供时间相关的函数，如获取当前时间、等待指定时间等。
- datetime 模块：提供日期和时间的处理函数，如获取当前日期、计算时间差等。
- random 模块：提供随机数生成函数，如生成随机整数、随机数等。
- math 模块：提供数学函数，如三角函数、对数函数、指数函数等。
- re 模块：提供正则表达式处理函数，如匹配、替换、分割等。
- json 模块：提供 JSON 数据的编码和解码函数，如将 Python 对象转换为 JSON 字符串，或将 JSON 字符串解析为 Python 对象。
- urllib 模块：提供与 URL 相关的函数，如解析 URL、编码 URL 等。
  
操作系统接口
os 模块提供了与操作系统相关联的函数，如文件路径操作、环境变量访问等。