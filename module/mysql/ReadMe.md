# MySQL

## SQL语言

SQL是数据库标准化语言，素有关系型数据库都适用。
结构化查询语言（Structured Query Language）SQL，是一种数据库查询和程序设计语言，用于存取数据以及查询、更新和管理关系数据库系统。

**DQL：数据查询语言**
    用于从表中获取数据，确定数据怎样在应用程序中给出。常用的动词：
        SELECT：查询数据
        FROM：指定要查询的表
        WHERE：指定查询条件
        ORDER BY：指定查询结果的排序顺序
        HAVING：指定查询结果的筛选条件
**DML：数据操作语言**
    用于增删改查数据库中的数据。常用的动词：
        INSERT：插入数据
        UPDATE：更新数据
        DELETE：删除数据
**DDL：数据定义语言**
    用于定义数据库的结构，如创建数据库、表、索引等。常用的动词：
        CREATE：创建数据库对象
        CREATE DATABASE：创建数据库
        CREATE TABLE：创建表
        CREATE INDEX：创建索引
        CREATE CONSTRAINT：创建约束
        ALTER：修改数据库对象
        DROP：删除数据库对象
        DROP DATABASE：删除数据库
        DROP TABLE：删除表
        DROP INDEX：删除索引
        DROP CONSTRAINT：删除约束
**DCL：数据控制语言**
    用于控制数据库的访问权限，通过GRANT和REVOKE语句获得许可，确定用户对数据库的访问权限。常用的动词：
        GRANT：授予数据库对象的访问权限
        REVOKE：撤销数据库对象的访问权限
**TCL：事务控制语言**
    用于控制数据库的事务，如开始事务、提交事务、回滚事务等。它的语句能确保被DML语句影响的表的所有行动及时得到更新。常用的动词：
        COMMIT：提交事务
        ROLLBACK：回滚事务
        SAVEPOINT：设置保存点，用于回滚到指定位置

## DDL语言

### 操作使用数据库

使用DDL语句 **创建数据库**
    CREATE DATABASE 数据库名 DEFAULT CHARACTER SET 字符集编码;

查看当前的数据库 **查看所有的数据库**
    SHOW DATABASES;

使用数据库 **切换到指定数据库**
       USE 数据库名;
       使用SELECT DATABASE()（SELECT SCHEMA()）查看当前数据库;

删除数据库 **删除指定数据库**
    DROP DATABASE 数据库名;

### 创建表和删除表

使用DDL语句 **创建表**
    CREATE TABLE 表名 (
        字段名 数据类型,
        字段名 数据类型,
        ...
    );

查看表 **查看所有的表**
    SHOW TABLES;

删除表 **删除指定表**
    DROP TABLE 表名;

修改表名 **修改表名**
    ALTER TABLE 旧表名 RENAME 新表名;

修改列表 **修改表字段**
    ALTER TABLE 表名 CHANGE COLUMN 旧列名 新列名 类型;

修改列表的列类型 **修改表字段的类型**
    ALTER TABLE 表名 MODIFY 字段名 新类型;

添加新的列 **添加表字段**
    ALTER TABLE 表名 ADD COLUMN 字段名 数据类型;

删除列 **删除表字段**
    ALTER TABLE 表名 DROP COLUMN 字段名;

### MySQL中的数据类型

**整数类型**
    tinyint(m): 1字节，-128~127
    smallint(m): 2字节，-32768~32767
    mediumint(m): 3字节，-8388608~8388607
    int(m): 4字节，-2^31~2^31-1
    bigint(m): 8字节，-2^63~2^63-1
    m 指的是显示长度不表示存储长度，当字段指定了zerofill时，会自动在数字前面补0，使显示长度等于m值

**浮点数类型**
    float(m,d): 单精度浮点类型，m表示总精度，d表示小数位数
    double(m,d): 双精度浮点类型，m表示总精度，d表示小数位数

**字符类型**
    char(m): 固定长度字符类型，m表示字符长度，最多255个字符节
    varchar(m): 可变长度字符类型，m表示字符长度，最多65535个字符节
    text: 3字节，m表示字符长度，最多65535个字符节
    tinytext(m): 可变长度字符类型，m表示字符长度，最多255个字符节
    mediumtext(m): 3字节，m表示字符长度，最多16777215个字符节
    longtext(m): 4字节，m表示字符长度，最多4294967295个字符节

**日期类型**
    date：日期类型，格式为YYYY-MM-DD
    time：时间类型，格式为HH:MM:SS
    datetime：日期时间类型，格式为YYYY-MM-DD HH:MM:SS
    timestamp：时间戳类型，格式为YYYYMMDD HHMMSS

**二进制类型**
    blob 和text存储方式不同，text以文本方式存储，英文存储区分大小写，blob 以二进制方式存储，不区分大小写；
    blob 粗出的数据只能整体取出；
    text 可以指定字符集，blob不用指定字符集；

### MySQL 中的约束

关系型数据库中的约束类型：
主键约束：PRIMARY KEY
    不允许为空；
    唯一值；
外键约束：FOREIGN KEY
    允许空值；
    允许重复；
    引用其他表的主键；
唯一约束：UNIQUE
    相同值只能出现一次；
    允许为多个列添加唯一性约束；
    保证数据唯一性
非空约束：NOT NULL
    不允许为空；
检查约束：CHECK（MySQL目前不支持 检查约束）
    可以自定义约束条件；
    保证满足自定义的约束条件；

数据库约束是对表中的数据进一步的线子，保证数据的正确性、有效性和完整性。

#### 添加主键约束

**单一主键**
    使用一个列作为主键列，当该列有值重复时，则违反唯一约束。

**联合主键**
    使用多个列作为主键列，当多个列的值都相同时，则违反唯一约束。

**添加主键约束**
    ALTER TABLE 表名 ADD PRIMARY KEY (列名);
    主键自增长：
        ALTER TABLE 表名 MODIFY 主键 类型 AUTO_INCREMENT;
        一个表中只能有一列为自动增长；
        自动增长的列类型只能是整数类型；
        自动增长只能添加到具备主键约束的列上；
        删除主键，如果该键具备自动增长能力，需要先去掉自动增长然后删除约束。

**删除主键约束**
    ALTER TABLE 表名 DROP PRIMARY KEY;
    如果主键具备自动增长，则需要先去掉自动增长能力，再删除主键约束。
    alter table 表名 modify 主键 int;

#### 添加外键约束

**外键约束**
    引用其他表的主键，当引用的主键值不存在时，则违反外键约束。
    ALTER TABLE 表名 ADD CONSTRAINT 约束名 FOREIGN KEY(列名) REFERENCES 参照的表名(参照的列名);

**删除外键约束**
    ALTER TABLE 表名 DROP FOREIGN KEY 约束名;

#### 添加唯一约束

**唯一约束**
    当列的值重复时，则违反唯一约束。
    ALTER TABLE 表名 ADD CONSTRAINT 约束名 UNIQUE(列名);
        约束名一般使用 表名字_uk 来当作约束名字

**删除唯一性约束**
    ALTER TABLE 表名 DROP KEY 约束名;

#### 非空约束

**非空约束**
    当列的值为空时，则违反非空约束。
    ALTER TABLE 表名 MODIFY 列名 数据类型 NOT NULL;

**删除非空约束**
    ALTER TABLE 表名 MODIFY 列名 数据类型 NULL;

#### 创建表时添加约束

**查询表中的约束信息**
    SHOW KEYS FROM 表名;

## DML操作语言

**INSERT：添加数据**
    选择插入：
        INSERT INTO 表名(列名1,列名2,列名3...) VALUES(值1,值2,值3...)
    完全插入：
        INSERT INTO 表名 VALUES(值1,值2,值3...)
        注意：完全插入时，列名和值的顺序必须一致，如果主键是自动增长的，需要使用null/default/0来占位；

**UPDATE：更新数据**
    UPDATE 表名 SET 列名=值, 列名=值 WHERE 条件;
    注意：更新数据时，如果条件为空，则会更新表中的所有数据；

**DELETE：删除数据**
    DELETE FROM 表名 WHERE 条件;
    注意：删除数据时，如果条件为空，则会删除表中的所有数据；

**清空表**
    TRUNCATE TABLE 表名;
    注意：清空表时，会删除表中的所有数据，但是表的结构不会被改变；

**默认值**
    可以使用DEFAULT为列指定默认值，当插入数据时，如果没有指定该列的值，则会使用默认值。
    创建表时，可以为列指定默认值：
        CREATE TABLE 表名(列名 数据类型 DEFAULT 默认值, ...);
    修改表添加新列并指定默认值：
        ALTER TABLE 表名 ADD COLUMN 列名 数据类型 DEFAULT 默认值;
    插入值时默认直处理：
        如果在插入数据时没有指定该列的值，会将默认直添加到该列中，如果是完全插入，需要使用default来占位。

## DQL 查询语言

### SELECT 查询数据

**列选择**：可以使用SELECT语句查询表中的列。
**行选择**：可以使用SELECT语句查询表中的行。
**连接**：可以使用SELECT语句将多个表中的数据进行连接查询。

#### 基本查询语法

SELECT *|{[DISTINCT] column | expression [AS alias], ...} FROM 表名;
包含一个select语句，指定表中的列，可以使用*表示查询所有列。
包含from子句，指定要查询的表。

| 语句 | 含义 |
| --- | --- |
| SELECT | 是一个或多个字段的列表 |
| * | 指定查询所有列 |
| DISTINCT | 过滤重复值，只返回不同的值 |
| column \| expression | 选择指定的字段或表达式 |
| AS alias | 为字段或别名指定一个别名 |

1. 查询表中的所有列
    SELECT * FROM 表名;
2. 查询指定列
    SELECT 列名1,列名2 FROM 表名;

#### 查询中的算数表达式

算数表达式可以修改查询结果的格式，不影响表中的数据。
一个算数表达式包含：列名，固定的数字值，算数运算符（+,-,*,/）

#### MySQL 中定义空值

null 表示空值，不表示任何值。
**包含空值的算数表达式值为空**

#### MySQL中的别名

**列别名**
    列别名是为查询结果中的列指定一个别名，使用AS关键字指定别名。
    SELECT 列名 AS 别名 FROM 表名;
    SELECT 列名 别名 FROM 表名;

**表别名**
    表别名是为查询结果中的表指定一个别名，使用AS关键字指定别名。
    SELECT 表别名.列名 FROM 表名 AS 表别名;
    通过[表别名.]可以查看到当前表中包含的列，便于快速引用

#### MySQL中去除重复

**DISTINCT**
    DISTINCT关键字可以去除查询结果中的重复值，只返回不同的值。
    SELECT DISTINCT 列名 FROM 表名;（会将列名中的重复值去除）
    SELECT DISTINCT 列名1,列名2 FROM 表名;（会将列名1和列名2中的重复值去除）
    注意：DISTINCT对查询的结果进行去重，而不是仅仅对某列进行去重。

#### 查询中的行选择

使用 WHERE 子句可以过滤查询结果，只返回符合条件为TRUE的行。
WHERE 子句包含一个必须满足的条件，紧跟着 FROM 子句。
SELECT * FROM 表名 WHERE 条件;

#### MySQL中的比较条件

= 等于
    SELECT * FROM 表名 WHERE 列名=值;
\> 大于
    SELECT * FROM 表名 WHERE 列名>值;
\>= 大于等于
    SELECT * FROM 表名 WHERE 列名>=值;
< 小于
<= 小于等于

    用于比较两个值的大小关系。
    SELECT * FROM 表名 WHERE 列名<值;
    SELECT * FROM 表名 WHERE 列名<=值;
<> 不等于(或者!=)
    用于比较两个值是否不相等。
    SELECT * FROM 表名 WHERE 列名<>值;

#### MySQL中的其他比较条件

**BETWEEN AND**
    用于判断值是否在两个值之间。
    SELECT * FROM 表名 WHERE 列名 BETWEEN 值1 AND 值2;
    是一个闭区间[ ]
**IN**
    用于判断一个值是否在多个值中。
    SELECT * FROM 表名 WHERE 列名 IN(值1,值2,值3...)
**LIKE**
    匹配一个字符串模板。做字符串的模糊查询。
    SELECT * FROM 表名 WHERE 列名 LIKE '%值%';
**IS NULL**
    用于判断一个值是否为空值。
    SELECT * FROM 表名 WHERE 列名 IS NULL;

#### 逻辑条件

AND： 与
    用于将多个条件组合起来，表示所有条件都为TRUE时，结果为TRUE。
    SELECT * FROM 表名 WHERE 条件1 AND 条件2;
OR： 或，或操作符。
    用于将多个条件组合起来，表示任意一个条件为TRUE时，结果为TRUE。
    SELECT * FROM 表名 WHERE 条件1 OR 条件2;

NOT： 非，非操作符。
    用于将一个条件取反，表示条件为FALSE时，结果为TRUE。
    SELECT * FROM 表名 WHERE NOT 条件;
    注意：NOT操作符只能用于单个条件，不能用于多个条件的组合。

#### 使用 ORDER BY 排序

使用 ORDER BY 子句可以对查询结果进行排序。

- ASC： 升序
- DESC： 降序
  
ORDER BY 字句跟在 SELECT 语句 最后面。
SELECT * FROM 表名 ORDER BY 列名 ASC/DESC;

SELECT 语句执行顺序：

1. WHERE 子句
2. FROM 子句
3. SELECT 子句
4. ORDER BY 子句

**多列排序**
    可以对多个列进行排序，每个列可以指定排序方向。
    SELECT * FROM 表名 ORDER BY 列名1 ASC/DESC,列名2 ASC/DESC;

## SQL 函数

函数是 SQL 的一个非常强有力的特性，函数能够用于下面的目的：

- 执行数据计算
- 修改单个数据项
- 操纵输出进行行分组
- 格式化显示的日期和数字
- 转换列数据类型

SQL 函数有输入参数，且总有一个返回值。

**函数分类**：
单行函数：
    对单个行进行运算，并且每行返回一个结果。
    常见的函数类型：字符、数字、日期、转换
多行函数：
    可以操纵成组的行，每个行组给出一个结果，也被称为组函数。

### 单行函数

- 操纵数据项
- 接受多个参数并且返回一个值
- 作用于每一个返回行
- 每行返回一个结果
- 可以修改数据类型
- 可以嵌套
- 接受多个参数，参数可以是一个列或者一个表达式

#### 单行函数-字符函数

**大小写处理函数**
    LOWER(s) | LCASE(s): 将字符串s 转换为小写； SELECT LOWER('Hello World!');
    UPPER(s) | UCASE(s): 将字符串s 转换为大写； SELECT UPPER('hello world!');

**字符处理函数**
    LENGTH(s): 返回字符串s 的长度； SELECT LENGTH('Hello World!');
    CONCAT(s1,s2,...): 将字符串s1,s2,...连接起来； SELECT CONCAT('Hello',' ','World!');
    LPAD(s,len,pad): 从字符串s 的左侧开始填充字符pad，直到字符串s 的长度为len； SELECT LPAD('Hello',10,'!');
    LTRIM(s): 从字符串s 的左侧开始删除空格； SELECT LTRIM(' Hello World!');
    REPLACE(s,old,new): 将字符串s 中的所有old替换为new； SELECT REPLACE('Hello World!','World','MySQL');
    REVERSE(s): 返回字符串s 的反转；； SELECT REVERSE('Hello World!');
    RPAD(s,len,pad): 从字符串s 的右侧开始填充字符pad，直到字符串s 的长度为len； SELECT RPAD('Hello',10,'!');
    RTRIM(s): 从字符串s 的右侧开始删除空格； SELECT RTRIM(' Hello World!');
    SUBSTRING(s,start,end): 从字符串s 的start位置开始，返回end-start个字符； SELECT SUBSTRING('Hello World!',6,10); 
    SUBSTR(s,start,len): 从字符串s 的start位置开始，返回len个字符； SELECT SUBSTR('Hello World!',6,4);
    TRIM(s): 从字符串s 的左侧和右侧删除空格； SELECT TRIM(' Hello World!');

#### 单行函数-数字函数

**ROUND(column|expression, n)函数：**
    四舍五入函数，将column|expression四舍五入到n位小数。n为可选参数，默认值为0（保留整数部分）。
    如果第二个参数是–2，值被四舍五入到小数点左边两位。
    SELECT ROUND(31.1415926,2); -- 31.14
    SELECT ROUND(31.1415926,0); -- 31
    SELECT ROUND(31.1415926,-1); -- 0
**TRUNCATE(column|expression, n)函数：**
    截断函数，将column|expression四断到n位小数。n为可选参数，默认值为0（保留整数部分）。
    SELECT TRUNCATE(31.1415926,2); -- 31.14
    SELECT TRUNCATE(31.1415926,0); -- 31
    SELECT TRUNCATE(31.1415926,-1); -- 30
**MOD(column|expression, n)函数：**
    取余函数，返回column|expression除以n的余数。
    SELECT MOD(31,2); -- 1
    SELECT MOD(31,3); -- 2

#### 单行函数-日期函数

MySQL中允许使用字符串表示日期，但是字符串必须符合日期格式: 'YYYY-MM-DD HH:MM:SS' || 'YYYY/MM/DD HH:MM:SS'

CURDATE()
    返回当前日期； SELECT CURDATE();
CURTIME()
    返回当前时间； SELECT CURTIME();
DAY(date)
    返回日期date 的日期部分； SELECT DAY('2023-01-01'); -- 1
MONTH(date)
    返回日期date 的月份部分； SELECT MONTH('2023-01-01'); -- 1
YEAR(date)
    返回日期date 的年份部分； SELECT YEAR('2023-01-01'); -- 2023
NOW()
    返回当前日期和时间； SELECT NOW();

#### 单行函数-转换函数

隐式数据类型转换：

显示数据类型转换：
    显示数据类型转换是指需要依赖转换函数来完成相关类型的转换；
    DATE_FORMAT(date,format) 将日期转换成字符串;
    STR_TO_DATE(str,format) 将字符串转换成日期;

#### 单行函数-通用函数

| 函数 | 描述 | 示例 |  
| --- | --- | --- |
| IF(expr, v1, v2) | 如果expr 为真，返回v1，否则返回v2 | SELECT IF(1>0,'是','否'); -- '是' |
| IFNULL(expr, v) | 如果expr 为NULL，返回v，否则返回expr | SELECT IFNULL(NULL,'默认值'); -- '默认值' |
| ISNULL(expression) | 判断表达式是否为空，空的话返回1，否则返回0 | SELECT ISNULL(NULL); -- 1 |
| NULLIF(expr1, expr2) | 比较两个参数是否相同，如果相同则返回NULL，否则返回expr1 | SELECT NULLIF(NULL,'默认值'); -- '默认值' |
| COALESCE(expr1, expr2, ...) | 返回第一个非NULL的参数 | SELECT COALESCE(NULL,2,3); -- 2 |
| CASE expr WHEN result THEN result WHEN expr THEN result ELSE result END | 根据expr 的值返回不同的结果 | SELECT CASE WHEN 1=1 THEN '是' ELSE '否' END; -- '是' |

## 多表查询

整体分为 5 大类：内连接、外连接、自连接、交叉连接、自然连接，同时区分隐式逗号写法、显式 JOIN 写法。

**笛卡尔积**
多张表无条件关联查询时，第一张表每一行，都会匹配第二张表所有行，最终总条数 = 表 A 行数 × 表 B 行数 × 表 C 行数……，这份全排列组合结果就是笛卡尔积

优缺点：
    - 弊端：
        - 数据爆炸：3 张表各 1000 行，结果就是 10 亿行，查询卡死、内存打爆；
        - 大量脏数据：绝大多数行没有业务意义，需要手动过滤；
        - 统计出错：求和、计数会重复翻倍。
    - 优点（少数场景需要）：
      - 商品所有颜色 + 所有尺码排列组合；
      - 日历维度：所有日期 × 所有门店生成全量台账。

**内连接**
    值返回匹配上的数据，匹配不上的数据全部丢掉。

1. 等值内连接
    ON 字段=字段，主键关联外键（用户 id = 订单 uid）
2. 非等值内连接
    ON 使用> < >= <= != BETWEEN，无等号，用于区间匹配

```sql
-- 显式（推荐）
SELECT * FROM user u INNER JOIN orders o ON u.id=o.uid;
-- 隐式逗号写法（FROM逗号，WHERE写关联）
SELECT * FROM user u,orders o WHERE u.id=o.uid;
```

**外连接**
    保证某一张表所有数据一定存在，无匹配的字段填充NULL。
    核心规则：右表筛选条件写ON，不能写 WHERE，否则退化成内连接

1. LEFT JOIN 左外连接（高频）：左表全部保留，右表匹配不到为 null。

```sql
SELECT * FROM user LEFT JOIN orders ON user.id = orders.uid;
```

2. RIGHT JOIN 右外连接（不推荐）：右表全部保留，可调换表改为 LEFT，统一规范。

```sql
SELECT * FROM user RIGHT JOIN orders ON user.id = orders.uid;
```

3. 全外连接：MySQL 用LEFT JOIN UNION RIGHT JOIN拼接，保留两张表所有数据。

```sql
-- 左连接所有用户
SELECT u.id, u.name, o.oid, o.goods FROM user u LEFT JOIN orders o ON u.id=o.uid
UNION
-- 右连接独有的订单（排除已经被左连接查到的数据，去重）
SELECT u.id, u.name, o.oid, o.goods FROM user u RIGHT JOIN orders o ON u.id=o.uid WHERE u.id IS NULL;
```

**自连接**
同一张表自己 JOIN 自己，必须起两个不同别名；底层依旧可以是等值 / 非等值、内连接 / 左连接。
专门解决树形层级数据：员工 - 领导、分类 - 父分类

**交叉连接 CROSS JOIN**
专门生成笛卡尔积，无 ON，左表每一行匹配右表所有行。
语法：A CROSS JOIN B / FROM A,B 无WHERE。
正常业务不用，只做全排列组合

```sql
SELECT *
FROM user u
CROSS JOIN orders o
```

**自然连接**
特殊的等值内连接，不需要手动写 ON 字段=字段。
**MySQL 会自动检索两张表名称、数据类型完全一致的字段，自动做等值匹配；并且会自动合并重复的同名字段，最终结果只保留一份**。
分为两种：
NATURAL JOIN：自然内连接（只保留两边匹配数据）

```sql
SELECT * FROM user NATURAL JOIN orders;
```

等价于

```sql
SELECT * FROM user  INNER JOIN orders ON user.id = orders.id;
```

NATURAL LEFT JOIN：自然左连接（左表全部保留

```sql
SELECT * FROM user NATURAL LEFT JOIN orders;
```

|连接分类|是否必须写 ON|匹配规则|笛卡尔积风险|核心特点|推荐使用优先级|
|--|--|--|--|--|--|
|等值内连接|必须写 ON，使用=|两张表字段相等才匹配成功|极低|业务最常用，主键关联外键|★★★★★|
|非等值内连接|必须写 ON，使用> < >= <= != BETWEEN|依靠数值区间、大小关系匹配|较高，范围过宽会数据暴涨
用于薪资分级、分数区间、日期范围匹配|★★★☆☆|
|LEFT JOIN 左外连接|必须写 ON|左表所有数据全部保留，右表无匹配则为 NULL|仅正常一对多行数增加，不会全表相乘|需要完整保留主表全量数据|★★★★★|
|RIGHT JOIN 右外连接|必须写 ON|右表所有数据全部保留，左表无匹配则为 NULL|和 LEFT JOIN 一致|可互换表转为 LEFT，可读性差|★☆☆☆☆|
|自连接|必须写 ON，表必须起不同别名|本表字段互相关联，可等值 / 非等值|漏写 ON 直接出现笛卡尔积|专门处理层级、树形结构（领导 / 分类）|★★★☆☆|
|CROSS JOIN 交叉连接|禁止写 ON|左表每行匹配右表所有行，全排列|必然产生笛卡尔积|主动需要全部组合，日常业务极少用|★☆☆☆☆|
|NATURAL JOIN 自然连接|无需 ON，系统自动匹配|自动匹配所有同名同类型字段等值关联|不会产生笛卡尔积|不可控，字段变动容易出现隐性 bug|★☆☆☆☆（仅学习，线上禁用）|

**各方案使用场景**

1. 等值内连接 INNER JOIN（首选）
适用：只需要两边都有数据，不需要保留无关联记录。
例子：查询有下单记录的用户 + 订单；商品 + 分类，只查有分类的商品
2. 非等值内连接
适用：依靠区间匹配，不存在字段相等。
例子：员工薪资匹配薪资等级、考试分数匹配评级、日期范围匹配活动。
3. LEFT JOIN（最常用外连接）
适用：必须保留左表全部数据，不管有没有匹配。
例子：
查询所有用户，有订单展示订单，无订单显示 null；
查询所有商品，带出库存，没库存显示 null；
查询没有订单的用户：LEFT JOIN + WHERE 右表主键 IS NULL。
4. RIGHT JOIN
适用极少。所有场景调换两张表顺序改成 LEFT，统一代码风格。
比如查所有订单 + 用户 → orders LEFT JOIN user。
5. 自连接
固定两类场景：
层级上下级：员工、直属领导；部门、上级部门；
树形菜单：一级分类、二级分类、父分类。
推荐搭配 LEFT JOIN，保证顶级数据（老板 / 根分类）正常展示。
6. 交叉连接 CROSS JOIN
几乎不用，仅限需要全部排列组合：
批量生成商品 SKU：所有颜色 × 所有尺码；
统计台账：所有日期 × 所有门店，补全空白行；
批量造测试数据。
7. 自然连接 NATURAL JOIN
只用于学习理解，企业开发一律不用。
隐患：新增同名字段、改字段名，查询逻辑悄悄变化，bug 极难排查。

## 聚合函数

聚合函数也称之为多行函数，组函数或分组函数。聚合函数不象单行函数，聚合函数对行的分组进行操作，对每组给出一个结果。如果在查询中没有指定分组，那么聚合函数则将查询到的结果集视为一组。

### 聚合函数类型

```sql
SELECT 聚合函数(字段) FROM 表名 [WHERE 过滤];
```

**COUNT(DISTINCT expr,[expr...])**
行数统计。

- COUNT(*)：返回表中满足 SELECT 语句的所有列的行数，包括重复行，包括有空值列的行。
- COUNT(expr)：返回在列中的由 expr 指定的**非空值**的数。
- COUNT(DISTINCT expr)：返回在列中的由 expr 指定的**唯一的非空值的**数。

**AVG([DISTINCT] expr)**
返回在列中的由 expr 指定的**非空值**的平均值。

**SUM(expr)**
返回在列中的由 expr 指定的**非空值**的总和。

**MIN([DISTINCT] expr)**
返回在列中的由 expr 指定的**非空值**的最小值。

**MAX([DISTINCT] expr)**
返回在列中的由 expr 指定的**非空值**的最大值。

### 数据分组（GROUP BY）

GROUP BY 将一张表的数据按照指定字段拆分多组，配合聚合函数（COUNT/SUM/AVG/MAX/MIN）实现分组统计

```sql
SELECT 分组字段, 聚合函数(列)
FROM 表
[WHERE 原始行过滤]
GROUP BY 分组字段1, 分组字段2...
[HAVING 聚合后结果过滤]
[ORDER BY];
```

使用顺序：FROM → WHERE → GROUP BY → 聚合运算 → HAVING → SELECT → ORDER BY

**多字段分组**
GROUP BY 写多个字段，只有多个字段全部相同才算同一组。

**约束分组结果having**
WHERE：约束选择的行
HAVING：约束组；对查询出结果集分组后的结果进行过滤

## 子查询

把一条 SELECT 查询嵌套在另一条 SQL（外层主查询）内部。
内层 SQL 先执行，结果交给外层 SQL 使用；
子查询必须包裹在 () 内

子查询可以放到 **WHERE、FROM、SELECT、HAVING 等子句后面使用**

### 单行子查询

单行子查询是从内查询返回一行的查询，在该自查询类型中使用单一运算符操作（=、<>、>、<、>=、<=）。

### 多行子查询

返回值多于一行，使用多行比较符（IN、NOT IN、 ANY、ALL）。

**IN：**匹配内层结果里任意一个值
字段 IN (结果集) = 字段等于集合中任意一个，等价多个 OR

**ANY：**和子查询任意一个值比较满足即可
\> ANY：大于最小值；
\< ANY：小于最大值;

**ALL：**和子查询所有值比较都满足
\> ALL：大于最大值；
\< ALL：小于最小值;

## 索引

索引是数据库给数据表字段建立的目录，类似书本目录。
无索引：全表逐行扫描（全表扫描，遍历所有行，数据量大极慢）；
有索引：通过目录快速定位数据，不用遍历全表，大幅提升查询速度。

**代价：**
占用额外磁盘空间；
增删改（INSERT/UPDATE/DELETE）变慢：修改数据必须同步更新索引文件。

**使用原则**：查询多、改得少的字段建索引；频繁变动的字段不适合建索引。

### 索引类型

**普通索引**
    最基本的索引，没有任何限制
    查询索引：
        SHOW INDEX FROM table_name;
    创建索引：
        CREATE INDEX index_name ON table_name(column_name(length));
    修改表添加索引：
        ALTER TABLE table_name ADD INDEX index_name(column_name(length));
    删除索引：
        DROP INDEX index_name ON table_name;

**唯一索引**
    索引列的值唯一，但允许有空值。如果是组合索引，则列值的组合必须唯一
    创建索引：
        CREATE UNIQUE INDEX index_name ON table_name(column_name(length));
    修改表添加唯一索引：
        ALTER TABLE table_name ADD UNIQUE INDEX index_name(column_name(length));

**主键索引**
    特殊的索引，唯一的标识一条记录，不能为空，一般用primary key来约束
    修改表添加主键索引：
        ALTER TABLE table_name ADD PRIMARY KEY (column_name(length));

**联合索引**
    多个字段组合成一个索引，用于查询多个字段的组合值，只有在查询中使用了创建索引的第一个字段，索引才会被使用（最左前缀原则） 

    最左前缀原则：
        比如使用了name，address，salary创建组合索引，只能使用：
        name/address/salary
        name/address
        name/
        进行查询，使用address/salary 或者 salary索引都不会生效
    添加组合索引：
        ALTER TABLE table_name ADD INDEX index_name(column_name(length), column_name(length));

## MySQL 事务

事务（Transaction）是一组 SQL 语句的执行单元，这一批 SQL 要么全部执行成功，要么全部失败回滚，不会出现部分成功、部分失败的错乱数据。
典型场景：转账，A 扣钱、B 加钱，两条 SQL 必须同生共死。

- 事务是一个最小的不可再分的工作单元；通常一个事务对应一个完整的业务(例如银行账户转账业
务，该业务就是一个最小的工作单元)
- 一个完整的业务需要批量的DML(insert、update、delete)语句共同联合完成
- 事务只和DML语句有关，或者说DML语句才有事务。这个和业务逻辑有关，业务逻辑不同，DML
语句的个数不同

### 事务的特性ACID

**原子性**(ATOMICITY)
    事务中的操作要么都不做，要么就全做。
**一致性**(CONSISTENCY)
    一个事务应该保护所有定义在数据上的不变的属性(例如完整性约束)。在完成了一个成功的事务时，数据应处于一致的状态。
**隔离性**(ISOLATION)
    一个事务的执行不能被其他事务干扰。
**持久性**(DURABILITY)
    一个事务一旦提交，它对数据库中数据的改变就应该是永久性的

### 使用事务

TCL语句：
    start transaction: 开启事务
    commit: 提交事务
    rollback: 回滚事务

### 事务的并发问题

**脏读**
    一个事务读取到另一个事务未提交的数据，导致数据不一致。
**幻读**
    同一个事务内，两次按条件批量查询，中间别的事务INSERT/DELETE并提交，第二次查出多了 / 少了行，像出现幻觉。
    聚焦：新增、删除整行。
**不可重复读**
    同一个事务内，两次读取同一行数据，中间被其他事务 update 并提交，两次查询结果不一样。
    聚焦：update 修改单行。

### 事务的隔离级别

事务的隔离级别用于决定如何控制并发用户读写数据的操作。数据库是允许多用户并发访问的，如果多个用户同时开启事务并对同一数据进行读写操作的话，有可能会出现脏读、不可重复读和幻读问题，所以MySQL中提供了四种隔离级别来解决上述问题。
隔离级别由低到高，隔离越强，并发性能越差；兼顾平衡常用REPEATABLE READ（默认）。

|隔离级别|脏读|不可重复读|幻读|备注|
|--|--|--|--|--|
|READ UNCOMMITTED 读未提交|✅允许|✅允许|✅允许|基本不用，脏数据满天飞|
|READ COMMITTED 读已提交（Oracle 默认）|❌杜绝|✅允许|✅允许|能看到别人已提交的修改|
|REPEATABLE READ 可重复读（MySQL InnoDB 默认）|❌杜绝|❌杜绝|❌InnoDB 通过 MVCC 解决|日常开发最常用|
|SERIALIZABLE 串行化|❌杜绝|❌杜绝|❌杜绝|完全串行排队，并发极低，极少用|

查看MYSQL 默认隔离级别：
    SELECT @@transaction_isolation;

设置事务隔离级别
对当前session有效。
set session transaction isolation level read uncommitted;
set session transaction isolation level read committed;
set session transaction isolation level repeatable read;
set session transaction isolation level serializable;

## MySQL 的用户管理

MySQL 是一个多用户的数据库系统，按权限，用户可以分为两种：
root 用户（超级管理员），和由 root 用户创建的普通用户。

### 用户管理

#### 创建用户

CREATE USER username IDENTIFIED BY 'password';

**查看用户**：
SELECT USER,HOST FROM mysql.user;

**权限管理**
新用户创建完后是无法登陆的，需要分配权限。
GRANT **权限** ON 数据库.表 TO 用户名@**登录主机** IDENTIFIED BY "密码"

**登录主机**：
    %：匹配所有主机
    localhost: localhost 不会被解析成 IP 地址，直接通过 UNIXsocket 连接
    127.0.0.1: 会通过 TCP/IP 协议连接，并且只能在本机访问
    ::1：::1 就是兼容支持 ipv6 的，表示同 ipv4 的 127.0.0. 1
    例如：
    GRANT ALL PRIVILEGES ON *.* TO 'user'@'192.168.1.100' IDENTIFIED BY 'password';

**权限列表**：
    all：所有权限
    select：查询权限
    insert：插入权限
    update：更新权限
    delete：删除权限
    create：创建权限
    drop：删除权限
    execute：执行权限
    file：文件权限
    grant option：授权选项
    references：引用权限
    index：索引权限
    trigger：触发器权限

**刷新权限**：
    每次调整完权限，需要刷新才可以生效。
    FLUSH PRIVILEGES;

**删除用户**
    DROP USER username@'登录主机';
