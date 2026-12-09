---
title: SQL：查询、定义、更新与完整性约束
tags:
  - 数据库
  - SQL
  - 复习笔记
source: 'F:\课件\数据库\5 SQL.pdf'
date: 2026-11-12
course: 数据库
---

# SQL：查询、定义、更新与完整性约束

> [!abstract] 学习主线
> SQL 是声明式语言：描述需要什么结果，由数据库系统选择执行方法。本章把关系模型落实为可执行的建表、查询、更新和约束。复习时先掌握查询的逻辑顺序，再掌握聚合与量词，最后用三值逻辑检查边界情况。
> 课件以 SQL-92 为教学基线，另含 Oracle 扩展及触发器伪代码。本文统一把字段名中的连字符改成下划线，字符串使用单引号；代码注明方言或伪代码时不可直接当作通用 SQL 执行。

## 1. 共用银行数据库模式

以下银行查询均使用本节给出的完整关系模式；未列出实例数据的题目要求**写查询**，不要求计算具体结果。课件特定约定 `customer_name` 唯一；现实系统宜另设客户编号。

| 关系 | 属性 | 含义与键 |
|---|---|---|
| `Branch` | `branch_name, branch_city, assets` | 分行；主键 `branch_name` |
| `Customer` | `customer_name, customer_street, customer_city` | 客户；主键 `customer_name` |
| `Loan` | `loan_number, amount, branch_name` | 贷款；主键 `loan_number`，分行外键 |
| `Account` | `account_number, balance, branch_name` | 储蓄账户；主键 `account_number`，分行外键 |
| `Depositor` | `customer_name, account_number` | 储户与账户的关联；组合主键 |
| `Borrower` | `customer_name, loan_number` | 借款人与贷款的关联；组合主键 |

`Depositor` 允许一个客户有多个账户，也允许一个账户有多个客户，因此**账户数、客户数、关联记录数是三个不同的量**。`Borrower` 同理。

## 2. DDL：从关系模式到完整性约束

数据定义语言（Data Definition Language，DDL）定义表、属性类型、键、引用完整性等。数据库系统还提供存储、索引和权限相关语句，但具体语法常随产品变化。

### 2.1 常用类型及 NULL

| 类型 | 语义 | 易错点 |
|---|---|---|
| `CHAR(n)` | 定长字符串 | 可能补空格；比较行为受数据库影响 |
| `VARCHAR(n)` | 最大长度为 n 的变长字符串 | n 的字符/字节口径受实现和字符集影响 |
| `INTEGER`, `SMALLINT` | 整数、小整数 | 字节数与范围不能脱离具体产品断言 |
| `NUMERIC(p,d)` / `DECIMAL(p,d)` | 精确十进制，p 为总位数、d 为小数位数 | `NUMERIC(5,2)` 通常最多三位整数、两位小数 |
| `REAL`, `DOUBLE PRECISION`, `FLOAT(p)` | 近似浮点数 | 精度和存储由产品决定；金额通常用精确十进制 |
| `DATE`, `TIME` | 日期、时刻 | 字面量和时区类型需查方言 |

**NULL** 标记未知或不适用，并不是普通的数值、空串或零。列默认通常可空；`NOT NULL` 才禁止空值。课件给出的 `FLOAT(1–24)` 对应 4 字节、`FLOAT(25–53)` 对应 8 字节是特定实现规则，不能推广为所有 SQL 系统的保证。

### 2.2 建表、改表、删表

下面是根据课件客户模式整理的建表定义：

```sql
CREATE TABLE Customer (
    customer_name   VARCHAR(30) NOT NULL,
    customer_street VARCHAR(50),
    customer_city   VARCHAR(30),
    PRIMARY KEY (customer_name)
);

ALTER TABLE Customer ADD phone VARCHAR(20);
ALTER TABLE Customer DROP COLUMN phone;
DROP TABLE Customer;
```

新增的可空列若无默认值，已有行通常取 NULL。增加 `NOT NULL` 列、删除被引用列或表时，还要满足已有数据及依赖对象的要求。

> [!warning] DROP 与 DELETE
> `DROP TABLE` 删除表对象及其数据；`DELETE FROM` 删除表中的行，保留表定义。`DELETE` 没有 `WHERE` 会作用于所有行。

### 2.3 主键、候选键、CHECK 与 DOMAIN

完整性约束（Integrity Constraint，IC）是数据库状态必须满足的规则。相关数据发生改变时，系统按立即/延迟约束语义检查；不是靠用户自觉维护。

```sql
CREATE TABLE Enrolled (
    sid   CHAR(20),
    cid   CHAR(20),
    grade CHAR(2),
    PRIMARY KEY (sid, cid),
    CHECK (grade IN ('A', 'B', 'C', 'D', 'F'))
);
```

- `PRIMARY KEY (sid,cid)` 表示**属性组合**唯一且各组成列非空，不是 sid 与 cid 分别唯一。
- 一张表只有一个主键约束，可用多个 `UNIQUE` 表达其他唯一性要求。
- 关系理论的候选键应非空；用 SQL 表达其他候选键时，通常需要 **`UNIQUE` 加 `NOT NULL`**。可空列上的 UNIQUE 处理随方言而异。
- 不应把 `PRIMARY KEY(sid)`、`UNIQUE(cid,grade)` 随意加进选课表：前者会禁止同一学生选多门课，后者会禁止同课程两人同分。
- `CHECK` 对结果为 FALSE 的行拒绝；结果为 UNKNOWN 通常通过。因此 `CHECK(balance >= 0)` 本身并不禁止 NULL。

课件的自定义域示意（SQL 标准形式，产品支持程度不同）：

```sql
CREATE DOMAIN hourly_wage AS NUMERIC(5,2)
    CONSTRAINT wage_value_test CHECK (VALUE > 4.00);
```

约束名有助于定位报错。若工资必须已知，还需 `NOT NULL`；`VALUE > 4.00` 单独不能排除 NULL。

### 2.4 外键与引用动作

> [!example] 课件例题：学生删除后选课记录如何处理
> 学生关系 `Students(sid,name,login,age,gpa)` 的主键为 sid；选课关系 `Enrolled(sid,cid,grade)` 的主键为 `(sid,cid)`，其中 sid 引用 Students。当前全部数据如下。问：删除学生 53666 时，数据库可采取哪些引用完整性策略？

| Students.sid | name | login | age | gpa |
|---|---|---|---:|---:|
| 53666 | Jones | jones@cs | 18 | 3.4 |
| 53688 | Smith | smith@eecs | 18 | 3.2 |
| 53650 | Smith | smith@math | 19 | 3.8 |

| Enrolled.sid | cid | grade |
|---|---|---|
| 53666 | Carnatic101 | C |
| 53666 | Reggae203 | B |
| 53650 | Topology112 | A |
| 53666 | History105 | B |

**解答：** 默认 `NO ACTION` 会因仍有三条引用记录而拒绝删除；`CASCADE` 删除对应三条选课记录。`SET NULL` 在本题不合法，因为 sid 属于主键；`SET DEFAULT` 只有在默认 sid 本身合法且不破坏键约束时才可行，不能凭空设置不存在的学生编号。

```sql
CREATE TABLE Enrolled (
    sid CHAR(20),
    cid CHAR(20),
    grade CHAR(2),
    PRIMARY KEY (sid, cid),
    FOREIGN KEY (sid) REFERENCES Students(sid)
        ON DELETE CASCADE
        ON UPDATE CASCADE
);
```

外键一般可引用主键或合适的唯一键。非空外键值必须能找到被引用记录；若外键可空，NULL 的处理还受简单/完整匹配规则影响。更新被引用键与删除被引用行是不同事件，分别由 `ON UPDATE`、`ON DELETE` 决定。

### 2.5 参与约束与弱实体的落实

![部门管理关系中部门完全参与，经理由员工实体给出](./assets/5_SQL_p92_2.jpg)

图中 Departments 对 Manages 完全参与，管理关系到 Employees 有键约束：每个部门必须由一个员工管理。把经理外键放进部门表，并加 `NOT NULL`，可保证**每个部门有一个存在的经理**。

```sql
CREATE TABLE Department (
    did INTEGER PRIMARY KEY,
    dname VARCHAR(20),
    budget NUMERIC(12,2),
    manager_eid CHAR(11) NOT NULL,
    FOREIGN KEY (manager_eid) REFERENCES Employees(eid)
        ON DELETE NO ACTION
);
```

这不自动保证“经理也在本部门工作”，也不保证“每个员工至少管理一个部门”；这些是另外的跨关系约束。

![员工通过Policy拥有家属弱实体，家属以员工键和局部名共同标识](./assets/5_SQL_p94_2.jpg)

图中 Dependents 是弱实体，pname 是局部标识；`Policy` 还有 cost。映射时合并弱实体与标识联系，采用 `(eid,pname)` 作键：

```sql
CREATE TABLE Dependents (
    eid CHAR(11) NOT NULL,
    pname VARCHAR(30) NOT NULL,
    age INTEGER,
    cost NUMERIC(10,2),
    PRIMARY KEY (eid, pname),
    FOREIGN KEY (eid) REFERENCES Employees(eid)
        ON DELETE CASCADE
);
```

`ON DELETE CASCADE` 体现依赖生存：员工删除后，其家属记录不能独立留下。

## 3. 基本查询：多重集与逻辑求值顺序

```sql
SELECT [DISTINCT] 表达式列表
FROM 表或连接
WHERE 行条件
GROUP BY 分组列
HAVING 组条件
ORDER BY 排序列;
```

理解查询可按下面顺序模拟。优化器可能采用完全不同的物理执行方法，但结果必须遵守语义。

```text
FROM / JOIN 形成待处理行
        ↓
WHERE 只留下条件为 TRUE 的行
        ↓
GROUP BY 分组 → 每组计算聚合
        ↓
HAVING 只留下条件为 TRUE 的组
        ↓
SELECT 计算输出表达式 → DISTINCT（若指定）
        ↓
ORDER BY 排序
```

在无聚合的基本查询中，`SELECT DISTINCT ... FROM R1,...,Rm WHERE P` 对应关系代数的：

$$\pi_{a_1,\ldots,a_n}\bigl(\sigma_P(R_1\times\cdots\times R_m)\bigr).$$

SQL 默认是**多重集（bag）**语义：可以重复；关系代数的关系通常是集合。`DISTINCT` 才显式去重。没有 `ORDER BY` 的结果没有保证的顺序。

### 3.1 投影、DISTINCT 与计算列

> [!example] 课件例题：贷款中有哪些分行
> 给定 Loan 的全部数据如下，分别输出所有贷款记录的分行名，以及不重复的分行名。

| branch_name | loan_number | amount |
|---|---|---:|
| HKUST | 222 | 2 |
| CMTR | 333 | 1 |
| HKUST | 777 | 2 |

```sql
SELECT branch_name FROM Loan;
SELECT DISTINCT branch_name FROM Loan;
```

**解答：** 第一条输出多重集 `{HKUST,CMTR,HKUST}`，第二条输出集合 `{HKUST,CMTR}`。两者的显示顺序未指定。计算列例如 `SELECT loan_number, amount * 100 AS amount_scaled FROM Loan`，只改变输出，不修改 Loan 中的金额。

### 3.2 WHERE、BETWEEN 与别名

> [!example] 课件例题：贷款筛选
> 使用第1节完整银行模式。（1）找出 Perryridge 分行所有金额严格超过 1200 的贷款编号；（2）对下表贷款，找出金额在 90000 到 100000 之间（含端点）的贷款编号。

| loan_number | amount |
|---|---:|
| 1 | 95000 |
| 2 | 100000 |
| 3 | 4000 |

```sql
SELECT loan_number
FROM Loan
WHERE branch_name = 'Perryridge' AND amount > 1200;

SELECT loan_number
FROM Loan
WHERE amount BETWEEN 90000 AND 100000;
```

**解答：** 第二问返回编号 1、2。`BETWEEN a AND b` 相当于 `>= a AND <= b`。复合布尔表达式应加括号明确优先级；NULL 比较需见第8节。

`AS` 给输出表达式或关系起别名：`Loan AS l`、`l.loan_number AS loan_id`。别名方便消歧和自连接；使用关系别名后，在同一查询块中应统一使用它。`WHERE` 通常不能直接使用本查询块刚定义的 SELECT 别名。

### 3.3 LIKE、正则与排序

> [!example] 课件例题：街道包含 Main 的客户
> 使用 `Customer(customer_name,customer_street,customer_city)`，找出街道字符串包含子串 `Main` 的所有客户姓名；并说明如何将 Main、main、MAIN 一并匹配。

```sql
SELECT customer_name
FROM Customer
WHERE customer_street LIKE '%Main%';

-- 常见写法；实际大小写规则还取决于排序规则与字符集
SELECT customer_name
FROM Customer
WHERE LOWER(customer_street) LIKE '%main%';
```

`%` 匹配任意长度字符串（可空），`_` 匹配一个字符。`'_Main%'` 要求 Main 前恰有一个字符；若要匹配字面 `%` 或 `_`，可指定 `ESCAPE` 字符。

Oracle 的 `REGEXP_LIKE(customer_street,'Main','i')` 可忽略大小写；`c` 表示区分大小写、`n` 让点号匹配换行、`m` 调整多行锚点行为。正则与 LIKE 不是同一套语法：LIKE 的 `%` 在正则中通常只是普通字符。

课件的正则表达式 `'(a)\1'` 中，`\1` 是**引用第1个捕获组的匹配内容**，不是“重复1次”的通用计数语法；忽略大小写时能匹配 `SaAs` 中相邻的 aA。

排序可写 `ORDER BY customer_city ASC, customer_name DESC`，先比较城市，城市相同再比较姓名。`ASC` 为默认升序。只输出姓名又 `SELECT DISTINCT` 时，许多系统不允许按未出现在输出中的城市排序；若客户名确为键，可使用不带 DISTINCT 的查询，或把城市也选出。

## 4. 连接：行的匹配与重复的来源

`FROM Borrower,Loan` 是笛卡尔积；WHERE 补充匹配条件后才构成等值连接。现代写法用 `JOIN ... ON ...` 把连接条件与筛选条件分清。

> [!example] 课件例题：Perryridge 的借款客户
> 使用第1节全部银行模式。找出在 Perryridge 分行有贷款的客户姓名及其贷款编号，消除重复，并按姓名升序显示。

```sql
SELECT DISTINCT b.customer_name, l.loan_number
FROM Borrower AS b
JOIN Loan AS l ON l.loan_number = b.loan_number
WHERE l.branch_name = 'Perryridge'
ORDER BY b.customer_name;
```

**解答思路：** 先用贷款编号把“人—贷款”与“贷款—分行”接起来，再筛分行，最后投影。漏写连接条件会让每名借款人与每条贷款乱配。

### 4.1 自连接表达“至少一个”

> [!example] 课件例题：资产大于珠海至少一家分行
> 给定 Branch 的全部实例为下表，找出资产大于至少一家 Zhuhai 分行的分行名。课件英文一处写 Brooklyn，中文及实例使用 Zhuhai，本题按实例统一为 Zhuhai。

| branch_name | branch_city | assets |
|---|---|---:|
| 1 | Zhuhai | 10000 |
| 2 | Zhuhai | 50000 |
| 3 | Guangzhou | 60000 |

```sql
SELECT DISTINCT t.branch_name
FROM Branch AS t
JOIN Branch AS s ON t.assets > s.assets
WHERE s.branch_city = 'Zhuhai';
```

**解答：** 2 匹配分行1；3 匹配分行1和2。去重后返回 2、3。一个表取两个别名表示两次独立取行，不能把 `t` 与 `s` 当作始终同一行。

### 4.2 内连接与外连接（补充辨析）

内连接只保留匹配行；左外连接（`LEFT JOIN`）还保留左表未匹配行，右表列以 NULL 补齐。自然连接按所有同名列自动匹配，模式变化时容易改变查询语义，练习中优先写明确的 `ON`。

```sql
-- 补充示意：列出所有分行及账户数，包括0账户分行
SELECT b.branch_name, COUNT(a.account_number) AS account_count
FROM Branch AS b
LEFT JOIN Account AS a ON a.branch_name = b.branch_name
GROUP BY b.branch_name;
```

这里不能用 `COUNT(*)`：没有账户的分行仍有一条补空行，`COUNT(*)` 会得到1，而右侧非空键的 `COUNT(a.account_number)` 才得到0。把右表过滤条件放进 WHERE 可能删除补空行，使左连接失去保留效果。

## 5. 聚合、分组与 HAVING

### 5.1 聚合的输入是什么

| 聚合 | 含义 | NULL 行为 |
|---|---|---|
| `COUNT(*)` | 输入行数 | 包括含 NULL 的行 |
| `COUNT(a)` | a 的非空值数 | 忽略 a 为 NULL 的行 |
| `COUNT(DISTINCT a)` | a 的不同非空值数 | 先去重再计数 |
| `SUM(a)`, `AVG(a)` | 非空值之和、平均 | 忽略 NULL；AVG 分母不是总行数 |
| `MIN(a)`, `MAX(a)` | 非空值最小、最大 | 忽略 NULL |

对空输入，`COUNT` 返回0，`SUM/AVG/MIN/MAX` 通常返回 NULL。`SUM(DISTINCT balance)` 去掉的是**相等的金额值**，不是按账户身份去重。

![先筛选Perryridge账户余额，再将余额集合交给AVG计算](./assets/5_SQL_p43_2.jpg)

图展示从账户关系先取 Perryridge 的余额，再计算平均值的流程；图示结果120000属于该示意图，不能套用到下面另一个账户实例。

```sql
SELECT AVG(balance)
FROM Account
WHERE branch_name = 'Perryridge';
```

### 5.2 完整分组算例

> [!example] 课件例题：每个分行账户数与平均余额
> Account 的全部数据如下。（1）求每个出现的分行的账户数；（2）找出平均余额严格大于700的分行及平均余额；（3）找出平均余额最大的所有分行，保留并列。

| branch_name | account_number | balance |
|---|---|---:|
| Perryridge | a-102 | 400 |
| Brighton | a-217 | 750 |
| Perryridge | a-201 | 900 |
| Brighton | a-215 | 750 |
| Redwood | a-222 | 700 |

```sql
-- （1）每组计数
SELECT branch_name, COUNT(*) AS account_count
FROM Account
GROUP BY branch_name;

-- （2）先分组，再过滤组
SELECT branch_name, AVG(balance) AS avg_balance
FROM Account
GROUP BY branch_name
HAVING AVG(balance) > 700;

-- （3）WITH为常见现代SQL写法，非SQL-92基础语法
WITH branch_average AS (
    SELECT branch_name, AVG(balance) AS avg_balance
    FROM Account
    GROUP BY branch_name
)
SELECT branch_name
FROM branch_average
WHERE avg_balance = (SELECT MAX(avg_balance) FROM branch_average);
```

**解答及过程：**

| 分组 | 聚合输入余额 | COUNT | AVG | AVG > 700 |
|---|---|---:|---:|---|
| Perryridge | 400,900 | 2 | 650 | FALSE |
| Brighton | 750,750 | 2 | 750 | TRUE |
| Redwood | 700 | 1 | 700 | FALSE |

第2、3问均返回 Brighton（第2问同时返回750）。若不用 WITH，可把相同分组子查询写成两个派生表，分别计算每组平均与最大平均。

> [!warning] 分组常见错误
> 在本章 SQL-92 规则下，SELECT 的非聚合列必须在 GROUP BY 中。`SELECT branch_name,balance,COUNT(*) ... GROUP BY branch_name` 不合法，因为一个分组中可能有多个 balance。
> 课件“最大平均余额”示例在一个 FROM 派生表上起名 `result`，又在独立子查询里 `FROM result`：普通派生表别名不是可跨查询块复用的命名关系。应重复子查询、建立视图或使用上面的 CTE。

### 5.3 JOIN 后数客户，不能直接数行

> [!example] 课件例题：各分行不同储户数
> 银行模式见第1节。Depositor 与 Account 按账户编号连接后，所得 `(branch_name,customer_name)` 的全部行如下。求各分行不同储户数。

| branch_name | customer_name |
|---|---|
| Perryridge | John Wong |
| Downtown | Pat Lee |
| Uptown | John Wong |
| Perryridge | Jacky Chan |
| Uptown | Mary Kwan |
| Downtown | John Wong |
| Perryridge | John Wong |
| Downtown | May Cheung |

```sql
SELECT a.branch_name, COUNT(DISTINCT d.customer_name) AS customer_count
FROM Depositor AS d
JOIN Account AS a ON a.account_number = d.account_number
GROUP BY a.branch_name;
```

**解答：** Perryridge 为2、Uptown 为2、Downtown 为3。John Wong 在 Perryridge 出现两次，只算一位客户。每组内的 DISTINCT 与结果行的 `SELECT DISTINCT` 不是一回事。

## 6. 集合运算与嵌套子查询

### 6.1 UNION、INTERSECT、EXCEPT

两个操作数必须列数相同、对应列类型兼容；按列位置匹配，不按列名匹配。集合运算默认去重。

> [!example] 课件例题：存款客户与贷款客户
> 使用 `Depositor(customer_name,account_number)` 和 `Borrower(customer_name,loan_number)`。分别写出：（1）有存款或贷款或两者都有的客户；（2）两者都有的客户；（3）有存款但没有贷款的客户。

```sql
SELECT customer_name FROM Depositor
UNION
SELECT customer_name FROM Borrower;

SELECT customer_name FROM Depositor
INTERSECT
SELECT customer_name FROM Borrower;

SELECT customer_name FROM Depositor
EXCEPT
SELECT customer_name FROM Borrower;
```

**解答说明：** 三种运算对应并、交、差。传统 Oracle 教材用 `MINUS` 表示差；产品和版本支持需具体确认。

若同一元组在左输入出现 m 次、右输入出现 n 次，多重集版本的输出次数为：

| 操作 | 次数 |
|---|---:|
| `UNION ALL` | $m+n$ |
| `INTERSECT ALL` | $\min(m,n)$ |
| `EXCEPT ALL` | $\max(0,m-n)$ |

### 6.2 标量子查询与 IN

子查询本质仍是查询结果；使用场景决定其形状要求。标量子查询要求一列且至多一行：0行通常转为 NULL，多于1行报错。不能说“每个 SQL 语句都会返回关系/NULL/数值”，DDL 与更新语句不属于这种查询结果分类。

```sql
-- 金额超过全行贷款平均金额的贷款
SELECT loan_number, amount
FROM Loan
WHERE amount > (SELECT AVG(amount) FROM Loan);

-- 同时有贷款和存款的客户
SELECT DISTINCT customer_name
FROM Borrower
WHERE customer_name IN (SELECT customer_name FROM Depositor);
```

`IN` 检查成员资格，等价于 `= SOME`（或 `= ANY`）。`NOT IN` 等价于 `<> ALL`；当右侧可能包含 NULL 时要格外小心，第8节给出完整反例。

### 6.3 SOME/ANY 与 ALL：存在量词和全称量词

> [!example] 课件例题：与 Brooklyn 分行比较资产
> 使用 `Branch(branch_name,branch_city,assets)`。（1）找出资产大于 Brooklyn 至少一家分行的分行；（2）找出资产大于 Brooklyn 每一家分行的分行。不假定 Brooklyn 分行集合一定非空。

```sql
SELECT branch_name FROM Branch
WHERE assets > SOME (
    SELECT assets FROM Branch WHERE branch_city = 'Brooklyn'
);

SELECT branch_name FROM Branch
WHERE assets > ALL (
    SELECT assets FROM Branch WHERE branch_city = 'Brooklyn'
);
```

**解答：** SOME 把比较结果用 OR 合并，ALL 用 AND 合并。在子查询**非空且无 NULL**时，`x > SOME(S)` 可用 `x > MIN(S)` 理解，`x > ALL(S)` 可用 `x > MAX(S)` 理解。子查询为空时，SOME 为 FALSE，ALL 为 TRUE；而 MIN/MAX 返回 NULL，不能无条件替换。

课件语义演算的完整输入与结果：

| 表达式 | 结果 | 理由 |
|---|---|---|
| `5 > SOME(0,5,6)` | TRUE | 至少5>0 |
| `5 > SOME(5,6)` | FALSE | 无一满足 |
| `5 = SOME(0,5)` | TRUE | 存在等于5的值 |
| `5 <> SOME(0,5)` | TRUE | 存在不等于5的值0 |
| `5 > ALL(0,5,6)` | FALSE | 5>5为假 |
| `5 > ALL(0,4)` | TRUE | 两个比较都真 |
| `5 = ALL(4,5)` | FALSE | 5=4为假 |
| `5 <> ALL(6,10)` | TRUE | 两个比较都真 |

括号内是用于说明量词的**值集合记法**，实际 SQL 的 SOME/ALL 后面应写子查询。不要把 `<> SOME` 当成 `NOT IN`。

### 6.4 EXISTS 与相关子查询

`EXISTS(Q)` 只问 Q 是否至少有一行，不关心列值；即使一行的值全为 NULL，仍然为 TRUE。`SELECT 1` 和 `SELECT *` 在存在性检查中通常等价。

![相关EXISTS对每个外层储户检查内层是否存在同名借款人](./assets/5_SQL_p58_1.jpg)

图将相关子查询解释为外层逐行取储户 D、内层寻找同名借款人 B。这个循环是理解语义的模型，数据库未必真按双重循环执行。

> [!example] 课件例题：用存在性判断客户类别
> 使用第1节完整银行模式。分别找出：（1）同时有账户与贷款的客户；（2）有账户但无贷款的客户。输出客户姓名并去重。

```sql
SELECT DISTINCT d.customer_name
FROM Depositor AS d
WHERE EXISTS (
    SELECT 1 FROM Borrower AS b
    WHERE b.customer_name = d.customer_name
);

SELECT DISTINCT d.customer_name
FROM Depositor AS d
WHERE NOT EXISTS (
    SELECT 1 FROM Borrower AS b
    WHERE b.customer_name = d.customer_name
);
```

**解答要点：** 内层引用外层的 d，所以它的真假随外层客户改变。没有关联条件的 EXISTS 只会对所有外层行使用同一个真假结果。DISTINCT 仍有必要，因为同一储户可能有多个账户。

### 6.5 UNIQUE 谓词不等于“恰好一条”

课件介绍 SQL 标准的 `UNIQUE(subquery)`：判断子查询是否不存在重复行，许多常用数据库并未实现该谓词。为避免可空行的标准细节，以下讨论假定投影姓名非空。

> [!example] 课件例题：Perryridge 恰好一个或至少两个账户
> 使用第1节完整模式，且账户键与存款关联键正常成立。分别找出在 Perryridge 分行（1）恰好有一个账户；（2）至少有两个账户的客户，结果客户名去重。

可靠的可执行解法是按客户分组：

```sql
SELECT d.customer_name
FROM Depositor AS d
JOIN Account AS a ON a.account_number = d.account_number
WHERE a.branch_name = 'Perryridge'
GROUP BY d.customer_name
HAVING COUNT(DISTINCT a.account_number) = 1;  -- （2）改为 >= 2
```

**解答辨析：** 课件用 UNIQUE 检查内层投影 `R.customer_name` 是否重复。在内层确实只取当前客户于指定分行的账户时，2个账户会产生2个相同姓名。但0行也没有重复，所以 UNIQUE 为 TRUE，**不能单独保证恰好1个**，还必须要求 EXISTS。若内层改为投影唯一的账户编号，无论有几个账户都不会重复，也就测不出“至多一个”。

## 7. 除法：把“所有”改成“不存在缺少项”

> [!example] 课件例题：在所有 Brooklyn 分行都有账户
> 使用第1节完整银行模式。找出在每一家 `branch_city='Brooklyn'` 的分行都至少有一个账户的客户。候选客户首先按课件限定为出现在 Depositor 中的客户。

设 $S$ 为 Brooklyn 分行集合，$T_c$ 为客户 c 有账户的分行集合，则要求：

$$S\subseteq T_c\iff S-T_c=\varnothing.$$

```sql
SELECT DISTINCT d.customer_name
FROM Depositor AS d
WHERE NOT EXISTS (
    SELECT b.branch_name
    FROM Branch AS b
    WHERE b.branch_city = 'Brooklyn'
    EXCEPT
    SELECT a.branch_name
    FROM Account AS a
    JOIN Depositor AS x ON x.account_number = a.account_number
    WHERE x.customer_name = d.customer_name
);
```

**双重 NOT EXISTS 形式**不依赖 EXCEPT，也直接反映逻辑：不存在一家 Brooklyn 分行，使客户在这里没有账户。

```sql
SELECT DISTINCT d.customer_name
FROM Depositor AS d
WHERE NOT EXISTS (
    SELECT 1 FROM Branch AS b
    WHERE b.branch_city = 'Brooklyn'
      AND NOT EXISTS (
          SELECT 1
          FROM Depositor AS x
          JOIN Account AS a ON a.account_number = x.account_number
          WHERE x.customer_name = d.customer_name
            AND a.branch_name = b.branch_name
      )
);
```

按课件局部数据演示：Brooklyn 分行恰有 `{a,b}`，Ada 有账户的分行恰有 `{a,b,c}`，则差集为空，Ada 合格；多出的 c 不影响结果。

```text
目标分行 S      {a,b}
客户拥有 T_Ada  {a,b,c}
缺失 S-T_Ada    {}       → NOT EXISTS 为 TRUE
```

> [!important] 空目标集合与候选集合
> 若 Brooklyn 没有任何分行，条件对每个候选客户都真，称为空真。由于外层来自 Depositor，只会返回至少有一个账户的客户。若题目要求所有登记客户（包括无账户者）都作为候选，外层应改为 Customer，相关条件随之使用其姓名。
> 课件的 `NOT EXIST`、`depositer` 等拼写已在本文修正为 `NOT EXISTS`、`Depositor`。

## 8. NULL 与三值逻辑

### 8.1 比较、布尔运算与过滤

`NULL = 123`、`NULL <> 123`、`NULL = NULL` 都是 UNKNOWN（未知，记 U）。检测空值必须用 `IS NULL`、`IS NOT NULL`。算术中涉及 NULL 通常也得到 NULL。

| p | NOT p |
|---|---|
| T | F |
| F | T |
| U | U |

| p | q | p AND q | p OR q |
|---|---|---|---|
| T | T | T | T |
| T | F | F | T |
| T | U | U | T |
| F | T | F | T |
| F | F | F | F |
| F | U | F | U |
| U | T | U | T |
| U | F | F | U |
| U | U | U | U |

**WHERE、HAVING、JOIN ON 只有 TRUE 算满足**；FALSE 与 UNKNOWN 均不匹配。但 CHECK 通常允许 UNKNOWN，不能把两个场景混为一谈。

> [!example] 课件例题：NULL 下的 AND 与 OR
> Employee 的全部数据如下。分别求条件：（1）`supervisor_eno=123`；（2）`supervisor_eno=123 AND spouse_name='Alice'`；（3）`supervisor_eno=123 OR spouse_name='Alice'` 的 SELECT * 结果。

| eno | ename | supervisor_eno | spouse_name |
|---:|---|---:|---|
| 123 | Raymond | NULL | Alice |
| 200 | Peter | 300 | Mary |
| 300 | Mary | 123 | Peter |

**解答：**

| 员工 | 主管=123 | 配偶=Alice | AND | OR |
|---|---|---|---|---|
| Raymond | U | T | U | T |
| Peter | F | F | F | F |
| Mary | T | F | F | T |

第1问只返回 Mary；第2问为空关系；第3问返回 Raymond、Mary 的完整行。UNKNOWN 不是 FALSE，但二者都会被 WHERE 排除。

### 8.2 NOT IN 的 NULL 陷阱（自编完整算例）

> [!example] 自编例题
> 给定 `Candidate(x)` 的全部行为 `(1),(2)`；`Blocked(y)` 的全部行为 `(2),(NULL)`。求 `SELECT x FROM Candidate WHERE x NOT IN (SELECT y FROM Blocked)` 的结果，并改写为“排除能与某个非空Blocked值相等的候选值”。

**解答：** 1 对应 `1<>2 AND 1<>NULL`，结果 U；2 对应 `2<>2 AND 2<>NULL`，结果 F。没有任何行通过 WHERE，因此原查询为空。

```sql
SELECT c.x
FROM Candidate AS c
WHERE NOT EXISTS (
    SELECT 1 FROM Blocked AS b WHERE b.y = c.x
);
```

改写返回1。此改写明确采用相等匹配的反连接语义；若外层 x 也可能为 NULL，要另行决定 NULL 是否属于合法候选，再加 `c.x IS NOT NULL` 等条件，不能宣称 NOT EXISTS 与任意 NOT IN 无条件等价。

### 8.3 聚合与空值的联动

`AVG(10,NULL,20)` 的结果为15，不是10；`COUNT(*)` 为3，`COUNT(value)` 为2。全为空时 AVG 为 NULL。`COALESCE(expr,0)` 可将 NULL 换为0，但这是**业务语义选择**，例如未知余额不一定等于0。

分组把 NULL 归入同一组，DISTINCT/集合运算消重时也按相应的“非相异”规则处理 NULL，不能直接用 `NULL=NULL` 的 UNKNOWN 推断其消重行为。

## 9. DML：插入、删除与更新

### 9.1 INSERT VALUES 与 INSERT SELECT

显式列出列名可以避免表定义顺序变化导致插错列：

```sql
INSERT INTO Account(account_number, balance, branch_name)
VALUES ('A-9732', 1200, 'Perryridge');

INSERT INTO Account(account_number, balance, branch_name)
VALUES ('A-777', NULL, 'Perryridge');
```

只有列可空、分行存在、账户编号不冲突等条件都满足时才能成功。

> [!example] 课件例题：给贷款客户创建储蓄账户
> 使用第1节全部模式。为 Perryridge 的每条贷款创建一个余额为200的储蓄账户，以贷款编号作为新账户编号，并让该贷款的所有借款人成为新账户储户。假设编号类型兼容、新账户编号尚不存在、贷款编号唯一、关联表键合法。

```sql
INSERT INTO Account(account_number, balance, branch_name)
SELECT loan_number, 200, branch_name
FROM Loan
WHERE branch_name = 'Perryridge';

INSERT INTO Depositor(customer_name, account_number)
SELECT b.customer_name, l.loan_number
FROM Loan AS l
JOIN Borrower AS b ON b.loan_number = l.loan_number
WHERE l.branch_name = 'Perryridge';
```

**解答说明：** 先创建账户，再建立储户关联；两步宜在同一事务中，避免只完成一半。课件把第二条连接键误写成 `loan.account_number = borrower.account_number`，这两表都应使用 loan_number。共同借款人共享该贷款对应的新账户，不应为每个借款人重复插入同一账户。

### 9.2 DELETE 的目标与引用依赖

> [!example] 课件例题：按分行删除账户
> 使用第1节银行模式。（1）删除 Perryridge 的所有账户记录；（2）删除位于 Needham 城市的全部分行的所有账户。若 Depositor 通过账户编号引用 Account，且未启用级联删除，应如何保持引用完整性？

```sql
-- （1）若引用关系已配置ON DELETE CASCADE，可直接执行
DELETE FROM Account WHERE branch_name = 'Perryridge';

-- （2）无级联时，在同一事务内先删引用行，再删账户
DELETE FROM Depositor
WHERE account_number IN (
    SELECT a.account_number
    FROM Account AS a
    JOIN Branch AS b ON b.branch_name = a.branch_name
    WHERE b.branch_city = 'Needham'
);

DELETE FROM Account
WHERE branch_name IN (
    SELECT branch_name FROM Branch WHERE branch_city = 'Needham'
);
```

**解答说明：** 只删 Depositor 是删除储户关联，不是删除账户。课件第二个例子只展示了这一部分，实际完成题意还需要删除 Account。上述两步不删除 Branch 与 Customer。

### 9.3 UPDATE 与一次性分段更新

> [!example] 课件例题：按原余额分档增加余额
> 对 Account 的每一行，原余额严格大于10000者增加6%，其他非空余额增加5%。要求每行只增加一次；NULL 保持 NULL。

```sql
UPDATE Account
SET balance = CASE
    WHEN balance > 10000 THEN balance * 1.06
    ELSE balance * 1.05
END;
```

**解答：** 单条 CASE 根据更新前的行值决定分支。NULL 进入 ELSE 后，`NULL*1.05` 仍是 NULL。若用两条 UPDATE，顺序可能改变结果：先给 `<=10000` 加5%，原余额9800会变10290，随后又满足 `>10000` 而加6%，得到10907.4，错误地加了两次。先更新高档再更新低档在此特定规则下可避免跨档重更，但 CASE 更直接。

## 10. 视图、断言与触发器

### 10.1 视图：保存查询定义

> [!example] 课件例题：隐藏贷款金额
> 给定 `Loan(loan_number,amount,branch_name)`，创建只暴露分行和贷款编号的视图 Branch_Loan，并通过该视图查询 Perryridge 的贷款编号。

```sql
CREATE VIEW Branch_Loan AS
SELECT branch_name, loan_number FROM Loan;

SELECT loan_number FROM Branch_Loan
WHERE branch_name = 'Perryridge';

DROP VIEW Branch_Loan;
```

**解答说明：** 普通视图主要存查询定义，通常不独立存储查询结果；物化视图是另一概念。配合仅授予视图权限、收回基表权限，可控制可见列。是否允许通过视图更新取决于视图结构和产品规则，聚合视图通常不能直接按普通行更新。

### 10.2 断言：跨表的状态约束

`CREATE ASSERTION name CHECK(predicate)` 是标准中的数据库级约束形式，但主流产品常不支持。它规定所有相关变化后必须满足的状态；概念上不必把它理解为“每次数据库任意更新都机械全库扫描”。

> [!example] 课件例题：每个分行贷款总额小于存款总额
> 使用第1节模式，要求对每一个 Branch，关联贷款的金额总和严格小于关联账户余额总和。为补全空集边界，本题明确：没有贷款/账户时相应总和视为0，所有金额非空。

```sql
-- 标准断言示意；目标产品未必支持
CREATE ASSERTION sum_constraint CHECK (
    NOT EXISTS (
        SELECT 1 FROM Branch AS b
        WHERE COALESCE((
            SELECT SUM(l.amount) FROM Loan AS l
            WHERE l.branch_name = b.branch_name
        ), 0) >= COALESCE((
            SELECT SUM(a.balance) FROM Account AS a
            WHERE a.branch_name = b.branch_name
        ), 0)
    )
);
```

**解答：** 找不到任何“贷款总额≥存款总额”的违规分行，规则才成立。按本题严格小于且空和为0的约定，两边都无记录的分行不满足规则。课件未加 COALESCE：空和为 NULL 时比较成 UNKNOWN，可能漏掉需要检查的分行。不能把两个一对多明细表直接同时 JOIN 再 SUM，否则连接放大可能重复累计，应分别聚合。

### 10.3 触发器：事件、条件、动作

触发器（Trigger）可按数据库事件自动执行操作，通常需指定：**事件**（插入/删除/更新）、**时机**（BEFORE/AFTER/INSTEAD OF）、**粒度**（行/语句）、**条件**及**动作**。`OLD`、`NEW` 表示更新前后版本，语法随系统不同。

> [!example] 课件例题：透支转贷款
> 对第1节银行模式，当某 Account 更新后的 balance 为负数时，创建同分行的贷款，贷款编号使用该账户编号，金额取新余额的相反数；将该账户的全部储户建立为此贷款的借款人；最后把原账户余额设为0。假设贷款编号尚不存在且类型兼容。

```text
事件：账户余额更新
条件：NEW.balance < 0
动作：
  1. 插入 Loan(NEW.account_number, -NEW.balance, NEW.branch_name)
  2. 对每条 Depositor(customer, NEW.account_number)
     插入 Borrower(customer, NEW.account_number)
  3. 将该 Account.balance 置为0
```

**解答说明：** 例如新余额为-80，则应生成金额80的贷款，再把账户归零。课件 `define trigger ...` 为教学伪代码，不是通用 SQL；实际实现还需处理触发器递归、贷款编号重复、原有关联及事务原子性。在某些系统的 BEFORE 行触发器中直接修改 NEW.balance 更合适；不能照搬课件更新原表的写法而不查产品限制。

## 11. 本章小结与易错清单

| 复习点 | 判断标准 |
|---|---|
| 查询返回重复 | 默认允许；按结果需求使用 DISTINCT |
| 连接后计数 | 数的是客户、账户还是连接行？ |
| WHERE / HAVING | 前者筛行，后者筛聚合后的组 |
| SOME / ALL | 至少一个 / 每一个；务必检查空集与 NULL |
| EXISTS | 检查是否存在行，不检查投影值是否非空 |
| UNIQUE 谓词 | 不存在重复不代表恰好一行，空结果也无重复 |
| 除法 | 所需项减已拥有项为空；确定候选全集 |
| NULL | 用 IS NULL；WHERE只保留TRUE；NOT IN防NULL |
| 键与外键 | UNIQUE不自动等于非空候选键；引用动作还需满足其他约束 |
| 更新 | 条件应基于哪一版本的数据？多条语句会否重复作用？ |
| 断言与触发器 | 前者规定合法状态，后者响应事件执行动作 |

SQL 的核心困难并非关键字多，而是**结果的粒度、重复次数、量词范围和空值边界**。写完查询可按“先形成哪些行、每一步删掉什么、最终每行代表什么”逐层检查。

## 12. 自测题（均为自编，含完整条件与答案）

### 自测1：COUNT、AVG 和 DISTINCT

**题目：** 表 `T(id,v)` 的全部行为 `(1,10),(2,10),(3,NULL),(4,20)`，id 为非空主键。求 `COUNT(*)`、`COUNT(v)`、`COUNT(DISTINCT v)`、`SUM(v)`、`AVG(v)`、`AVG(DISTINCT v)`。

**答案：** 依次为4、3、2、40、$40/3$、15。AVG 的 NULL 行不计入分母，DISTINCT 按值去重。

### 自测2：没有账户的分行

**题目：** `Branch(branch_name)` 全部数据为 A、B；`Account(account_number,branch_name)` 全部数据为 `(x,A),(y,A)`，账户编号非空且唯一。写查询输出每个分行账户数，包含0账户分行，并给出结果。

**答案：**

```sql
SELECT b.branch_name, COUNT(a.account_number) AS n
FROM Branch AS b
LEFT JOIN Account AS a ON a.branch_name = b.branch_name
GROUP BY b.branch_name;
```

结果为 `(A,2),(B,0)`。COUNT(*) 会错误地把 B 的补空行计为1。

### 自测3：所有目标分行

**题目：** 目标分行集合为 `{A,B}`；候选客户全集为 `{甲,乙,丙}`；客户所拥有账户分行分别是甲 `{A,B,C}`、乙 `{A}`、丙 `{}`。问谁满足“每个目标分行都有账户”？若目标集合改为空集，答案如何变化？

**答案：** 原题只有甲满足；目标为空时三人全部满足，因为每个人的缺失目标集合都是空。若程序外层只从 Depositor 取候选，丙会在进入量词判断前被排除，这改变了候选全集。

### 自测4：更新跨阈值

**题目：** Account 只有一行余额9800。程序先执行 `UPDATE Account SET balance=balance*1.05 WHERE balance<=10000`，再执行 `UPDATE Account SET balance=balance*1.06 WHERE balance>10000`。求最终余额，并给出按原余额只加一次的正确写法。

**答案：** 先变10290，再变10907.4。正确写法是第9.3节的单条 CASE，结果应为10290。

### 自测5：唯一性与非空

**题目：** 要求员工表中 email 作为候选键：每个员工都必须有邮件地址，且两个员工不能相同。只写 `UNIQUE(email)` 是否充分？如何表达？

**答案：** 不充分，UNIQUE 通常允许可空情形，且不同产品对多个NULL处理不同。应定义 `email VARCHAR(254) NOT NULL UNIQUE`，并按业务另行明确大小写及规范化规则。
