---
title: ER 实体联系模型
tags: [数据库, ER模型, 概念设计]
source: 'F:\课件\数据库\2 ER-diagram.pdf'
date: 2026-11-12
course: 数据库
---

# ER 实体联系模型

> [!summary] 本章定位
> 用实体、属性、联系和约束表达现实需求，再由 [[3_Relational_Model_笔记]] 映射成关系表。先明确业务语义，不能仅靠画图猜约束。

## 1. 实体、实体集与属性

**实体（Entity）**是可区分的现实对象，例如某间教室、某位教师、某所大学；**实体集（Entity Set）**是一组同类型实体。职工 Tony 和 Ivy 是不同实体，但共享 Employee(name, address, age, phone) 这组属性。

ER 图中矩形表示实体集，椭圆表示属性，菱形表示联系，主键属性以下划线标识。

![Employee 的简单、复合、多值和派生属性表示](./assets/2_ER_diagram_p13_2.jpg)

| 属性类型 | 含义 | 例子与图形 |
|---|---|---|
| 简单 Simple | 不再分解成子属性 | name，普通椭圆 |
| 复合 Composite | 由若干子属性组成 | address → street、city、country |
| 多值 Multi-valued | 同一实体可以取多个值 | phone，双椭圆 |
| 派生 Derived | 可由其他属性计算 | age 由出生日期与当前日期计算，虚线椭圆 |

简单／复合和单值／多值是两组不同维度，不应把“简单”直接等同于“只有一个值”。课件个别页把 Derived 译成“继承属性”，应为**派生属性**，与 ISA 属性继承不同。

## 2. 键：唯一性与最小性

**超键（Superkey）**是能唯一标识实体的属性集合；**候选键（Candidate Key）**是没有多余属性的超键；**主键（Primary Key）**是选定的候选键。复合键含多个属性；业务中也可人为增加唯一的 EmpID。

> [!example] 课件键判断（完整条件）
> 一家公司的 Employee 有 ID、Name、Address 属性。ID 唯一；存在同名员工，但同名员工不住在同一地址，因此 {Name, Address} 也能唯一标识员工。判断 {ID}、{Name, Address}、{ID, Name, Address} 是否是超键和候选键。

| 属性集 | 超键 | 候选键 | 原因 |
|---|---|---|---|
| {ID} | 是 | 是 | ID 已唯一，不能再删属性 |
| {Name, Address} | 是 | 是，前提是两属性各自都不唯一 | 组合唯一且无冗余 |
| {ID, Name, Address} | 是 | 否 | 去掉 Name、Address 仍唯一 |

> [!warning] “最小”不是“最短”
> 候选键按**集合包含关系**判断极小，不是只挑属性数最少的一个。{ID} 有一个属性，{Name, Address} 有两个，二者仍可能同时是候选键。课件将 ID/HKID 混用，均按身份证标识理解。

## 3. 联系、联系属性和角色

**联系（Relationship）**描述多个实体之间的关联；**联系集**是同类联系的集合。联系的度数是参与的实体角色数。Work_in(Employee, Department) 是二元联系，一个实例是 Tony 在 SAI 工作。

联系也可以有属性，例如员工**在某部门的入职时间**依赖“员工—部门”组合，适合附在 Work_in 上，而不是不加区分地附在某个实体上。

**递归联系**连接同一实体集的不同角色，例如 Employees 通过 Reports_to 关联主管和下属：

```text
Employees（角色：Subordinate，下属）
         └── Reports_to ── Employees（角色：Supervisor，主管）
```

课件正文中 Supervisor/Subordinate 的中文对照有颠倒，应按上图区分。角色数为二，所以仍是二元联系，不能因为只出现一个实体集就称一元联系。

## 4. 基数约束：最多能关联多少

按 A 到 B 的方向描述：

| 类型 | 每个 A 对应的 B | 每个 B 对应的 A |
|---|---|---|
| 1:1 | 至多 1 | 至多 1 |
| 1:N | 任意多个 | 至多 1 |
| N:1 | 至多 1 | 任意多个 |
| M:N | 任意多个 | 任意多个 |

“任意多个”可以为零；“至多一个”也可以为零。换叙述方向，1:N 与 N:1 互换。课件采用指向“1”端的箭头表示键约束；必须先核对所用画法。

> [!example] 课件贷款联系（完整条件）
> Customer 与 Loan 通过 Borrower 联系。规定一个 Loan 至多属于一个 Customer，而一个 Customer 可以有零笔或多笔 Loan。Tony 已借 Loan 00001 和 00002。Ivy 能否再借同一笔 Loan 00001？
> **答案**：不能。这是 Customer:Loan=1:N，00001 不能同时属于 Tony 和 Ivy。若业务允许共同借款，应改成 M:N，而不是继续沿用原约束。

在上述 1:N 语义下，Borrower 联系实例由 loan-number 即可唯一确定，{customer-id, loan-number} 是超键但不极小；M:N 时通常需要两端键的组合。

## 5. 参与约束：至少关联多少

**全部参与（Total Participation）**要求实体集中的每个实体至少参加一次该联系，以双线表示；**部分参与（Partial Participation）**允许某些实体不参与，通常为单线。

![Loan 以双线全部参与 Borrower，Customer 以单线部分参与](./assets/2_ER_diagram_p39_2.jpg)

| 业务语句 | 约束类型 | 最小／最大数量 |
|---|---|---|
| 每笔贷款必须有借款人 | Loan 全部参与 | 最少 1 |
| 每笔贷款至多有一位借款人 | 指向 Customer 的键约束 | 最多 1 |
| 两者同时成立 | 全部参与 + 键约束 | 恰好 1 |

图中双线本身只规定最少一次；不能仅凭双线推断最多一个。建模时把“最少”和“最多”分开问，能避免多数基数错误。

## 6. 弱实体与标识联系

**强实体（Strong Entity）**具有独立的键。**弱实体（Weak Entity）**不能仅用自身属性在整个弱实体集中唯一标识，需要依赖拥有者实体及标识联系。

![Employee 通过 Policy 标识弱实体 Dependent，pname 是部分键](./assets/2_ER_diagram_p43_2.jpg)

- 弱实体：双矩形；标识联系：双菱形。
- 部分键／判别符（Partial Key / Discriminator）：只需在同一拥有者下唯一，通常用虚下划线。
- 弱实体键 = **拥有者的主键 + 弱实体部分键**。
- 弱实体必须全部参与其标识联系，每个弱实体在这一模型中依赖一个拥有者。

| 课件模型 | 拥有者键 | 部分键 | 弱实体完整键 |
|---|---|---|---|
| Employee owns Dependent(pname, age) | EmpID | pname | (EmpID, pname) |
| Loan owns Payment | loan-number | payment-number | (loan-number, payment-number) |

例如不同员工都可能有名为“小明”的亲属，只要在同一员工下 pname 不重复，组合键就成立。年龄不是可靠标识。弱不是“属性少”或“现实中地位低”，而是**标识依赖**。

## 7. ISA 层次与继承

ISA 表示子类“是一种”父类。子类继承父类的键和属性，并增加自己的属性或联系。

![Hourly_Emps 继承 Employees 的 ID、name、address，并增加时薪和工时](./assets/2_ER_diagram_p48_2.jpg)

```text
Employees(ID, name, address)
 ├─ Hourly_Emps：增加 Hour_wages、Hour_worked
 └─ Contract_Emps：增加 Contract_ID
```

两种独立约束：

| 约束 | 要回答的问题 | 两种选择 |
|---|---|---|
| 重叠 Overlap | 一个员工能同时属于多个子类吗？ | 允许重叠／互斥 Disjoint |
| 覆盖 Covering | 每个父类实体必须属于至少一个子类吗？ | 完全覆盖／部分覆盖 |

“互斥”不意味着“完全覆盖”。即使两子类不相交，也可能有员工两者都不是。使用层次可避免为无关员工存储无意义属性，也可把 Bonus 等联系只附在特定子类上。

## 8. 三元联系与转换

![员工、部门、地点共同参与 Work_in 三元联系](./assets/2_ER_diagram_p53_2.jpg)

> [!example] 课件三元联系的键问题（完整条件）
> Employees 的键为 EmpID，Departments 的键为 did，Locations 的键为 address。Work_in 表示“某员工为某部门在某地点工作”。图中未给出额外箭头或函数依赖。Work_in 的默认键是什么？
> **答案**：组合 (EmpID, did, address)。只有补充“某员工在某部门最多一个地点”等业务约束，才可能缩小为相应两属性组合，不能凭直觉删掉一个角色。

三元联系一般**不能直接替换为三组两两关联**，两两投影可能丢失“这三者一起”的信息。课件给出的通用方法是为**每个联系实例**创建人工实体 E，再把它分别连到 A、B、C。

课件完整三元实例及转换如下：

| 人工实体 | A | B | C |
|---|---|---|---|
| e1 | a1 | b1 | c1 |
| e2 | a2 | b1 | c1 |
| e3 | a2 | b1 | c2 |
| e4 | a2 | b2 | c2 |

由此构造 A—E：(a1,e1)、(a2,e2)、(a2,e3)、(a2,e4)；B—E：(b1,e1)、(b1,e2)、(b1,e3)、(b2,e4)；C—E：(c1,e1)、(c1,e2)、(c2,e3)、(c2,e4)。共同的 e 保留三者配对信息，代价是多存实体标识及连接。每个 E 必须恰好连接各端一个实体，并防止无意重复同一三元事实。

## 9. 本章小结与建模检查

先找对象与键，再找联系及角色；对每端分别问“至少几个、最多几个”；最后识别标识依赖、ISA 子类和多元联系。ER 模型是语义约束的说明，不只是图形符号的集合。

## 10. 自测题（自编，完整题面）

> [!question] 1. 属性判断
> Employee 保存 Address(Street, City)、可有多个 Phone，并由 BirthDate 计算 Age。分别应使用哪种属性表示？
> **答案**：Address 是复合属性，Phone 是多值属性，Age 是派生属性。

> [!question] 2. 最少与最多
> 每位学生必须且只能属于一个学院，每个学院可以暂时没有学生。Student→College 的基数、两端参与约束是什么？
> **答案**：N:1；Student 全部参与；College 部分参与。

> [!question] 3. 弱实体的键
> 每个 Order 有唯一 OrderID；订单内 ItemNo 不重复，但不同订单的 ItemNo 可相同。OrderLine 的其他属性为 Quantity。不给订单行额外全局编号时，主键是什么？
> **答案**：(OrderID, ItemNo)，其中 ItemNo 为部分键。

> [!question] 4. ISA 约束
> 员工可以同时是研究员和教师，也允许既不是研究员也不是教师。该 ISA 是互斥还是重叠，完全还是部分覆盖？
> **答案**：允许重叠，部分覆盖。

相关章节：[[1_introduction_to_databases_笔记]] · [[3_Relational_Model_笔记]] · [[6_Functional_Dependency_笔记]]
