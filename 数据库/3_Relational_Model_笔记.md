---
title: 关系模型与 ER 到关系模式的映射
tags: [数据库, 关系模型, ER映射]
source: 'F:\课件\数据库\3 Relational Model.pdf'
date: 2026-11-12
course: 数据库
---

# 关系模型与 ER 到关系模式的映射

> [!summary] 本章主线
> [[2_ER_diagram_笔记]] 描述现实语义，本章把语义转成表、主键、外键和约束，之后由 [[5_SQL_笔记]] 实现。关键是保存基数、参与和标识约束，不能只把图形名称抄成表名。

## 1. 关系模型术语

关系模型由 Codd 于 1970 年提出，以数学中的**关系（Relation）**为基础。关系模式记为 $R(A_1,\ldots,A_n)$；关系实例是符合模式的元组集合：

$$r(R)\subseteq \operatorname{dom}(A_1)\times\cdots\times\operatorname{dom}(A_n).$$

![Student 关系的表名、属性列、元组行和单元格属性值](./assets/3_Relational_Model_p5_2.jpg)

| 术语 | 表格对应 | 解释 |
|---|---|---|
| 关系名 | 表名 | 例如 Student |
| 属性 Attribute / Field | 列 | 例如 Student-id、Age |
| 元组 Tuple / Record | 行 | 一个学生的记录 |
| 属性值 | 单元格 | 该元组在该属性上的值 |
| 域 Domain | 合法取值集合 | 课件例：Age 在 0～100，Salary 为非负整数 |
| 关系模式 Schema | 结构描述 | 属性名称、域、键及其他约束 |

数学关系无重复元组，不依赖行顺序；SQL 默认允许重复，查询中必要时使用 DISTINCT。属性名明确时，列的物理展示顺序不影响逻辑含义。

### 主键与外键

**主键**唯一标识本表元组；**外键**用来引用另一个表（也可以是同一表）的候选键，SQL 中通常引用 PRIMARY KEY 或 UNIQUE 键。课件只讲引用主键的常见情形，“外键一定是另一表主键”的表述不够一般。

```text
Student(StudentID 主键, StudentName)
Course(CourseID 主键, CourseName)
Take(StudentID 外键, CourseID 外键, SemesterNo)
   ├── StudentID → Student.StudentID
   └── CourseID  → Course.CourseID
```

> [!warning] 键取决于业务
> 课件把 Take 的 (StudentID, CourseID) 选为主键，隐含每名学生每门课最多一条选课记录。若允许不同学期重修，则通常需要把 SemesterNo 加入键，或引入选课记录编号。外键本身不要求唯一，否则会错误限制一门课只能有一名学生。

## 2. 映射总规则

| ER 结构 | 常用映射 | 需保留的约束 |
|---|---|---|
| 强实体 | 一个表，包含简单属性 | 实体键作为主键 |
| 复合属性 | 拆成分量列 | 分量的域和约束 |
| 多值属性 | 另建 (实体键, 属性值) 表 | 组合主键、引用实体的外键 |
| 派生属性 | 按需计算，或受控存储 | 防止与基础数据不一致 |
| 弱实体 | 自身属性 + 拥有者键 | 主键=拥有者键+部分键 |
| 1:1 联系 | 任取一端放另一端键和联系属性 | 外键 UNIQUE；全部参与端 NOT NULL |
| 1:N 联系 | 在 N 端放 1 端键和联系属性 | 外键；N 端全参与时 NOT NULL |
| M:N 联系 | 独立联系表 | 两端键作外键，通常组合主键 |
| 多元联系 | 独立表包含各端键 | 依业务函数依赖确定候选键 |

主键／外键不能表达所有 ER 约束。例如“每个部门至少有一名员工”不能仅靠 Employee.dno 引用 Department 自动保证。

## 3. 公司 ER 映射贯穿例

![Employee、Department、Project、Dependent 及雇用、管理、监督和项目联系](./assets/3_Relational_Model_p14_2.jpg)

> [!example] 课件映射题的完整模型
> Employee(eid, name, bdate, addr, sex, salary)，键 eid；Department(number, dname)，键 number；Project(pnumber, pname, plocation)，键 pnumber。Dependent 是依赖 Employee 的弱实体，部分键 name，其他属性 sex、bdate、relationship。Works_for 为员工到部门的 N:1；Controls 为部门到项目的 1:N；Supervision 为主管员工到下属员工的 1:N 递归联系；Manages 为员工与部门的 1:1，部门全部参与，联系属性 start_date；Works_on 为员工和项目的 M:N，联系属性 hours。要求映射为关系模式，标明主键和外键。

### 3.1 强实体与属性

先得到 Employee、Department、Project 三表，分别用 eid、dnumber、pnumber 作主键。为统一名字，把 ER 中 Department.number 写成 dnumber。

- address 若有 city、street、country 等分量，则展开为列，避免把结构混成不可查询文本。
- 多值 phone 另建 `PhoneTable(eid, phone)`，主键 `(eid, phone)`，eid 引用 Employee。
- 派生信息可查询时计算；若物化保存，修改基础数据必须同步维护。例如由出生日期计算年龄，不宜长期存储易过时的固定 Age。

### 3.2 弱实体

![Dependent 通过拥有者 eid 和 dependent-name 组合标识](./assets/3_Relational_Model_p26_1.jpg)

`Dependent(eid, dependent_name, sex, bdate, relationship)`：主键 `(eid, dependent_name)`，eid 为非空外键。标识联系已由 eid 表达，一般不再额外建同义联系表。

### 3.3 1:1 的 Manages

把经理员工键加入 **Department**，改名 mgr_id，同时加入 mgr_start_date：

```text
Department(dnumber 主键, dname,
           mgr_id 外键→Employee.eid，UNIQUE，NOT NULL,
           mgr_start_date)
```

为什么放 Department？因为每个部门都必须有经理，但普通员工未必是经理；反向放进 Employee 会使非经理行大量出现 NULL。UNIQUE 保证一名员工至多管理一个部门，NOT NULL 保证每部门都有经理。

还可选独立表 `Manages(eid, dnumber, start_date)`，其中 eid 与 dnumber **各自唯一**，任选其一作主键。不能只给二者联合主键而不加单列唯一性，否则错误地允许多对多。如果联系很稀疏，独立表可避免大量空值，但“每部门必有一条 Manages”需另行保证。

如果双方都全部参与且始终一一对应，可考虑合并两表；仍应评估实体是否有独立生命周期及访问需求。

### 3.4 1:N 的三种应用

| 联系 | 在哪张表加列 | 外键指向 |
|---|---|---|
| Works_for | Employee.dno | Department.dnumber |
| Controls | Project.dnum | Department.dnumber |
| Supervision | Employee.super_id | Employee.eid |

原则是**1 端的键放 N 端**。反过来在 Department 中逐行放 eid，会重复部门名称、经理等信息；把多个 eid 放同一单元格则破坏简单属性组织。递归联系须区分角色，super_id 放在下属记录中，而不是主管记录中放一个下属编号。

也可独立建 `Works_for(eid, dnumber)`，但 eid 应唯一，才能保持一名员工至多一个部门。

### 3.5 M:N 的 Works_on

```text
Works_on(eid, pnumber, hours)
主键：(eid, pnumber)
外键：eid → Employee；pnumber → Project
```

hours 描述“员工在该项目的工时”，依赖双方组合。若直接并入 Employee，将为参加多个项目的员工重复整行个人信息；并入 Project 则重复项目内容。独立联系表同时避免这两类冗余。

> [!note] 原课件数据表的差异
> 三种存储方式的演示表把部分员工编号写成 2／3，并把项目编号写成 A01／A11，数值并非完全一致。因此这些表用于解释冗余结构，不将互相矛盾的行拼成同一数据库实例。

### 3.6 最终模式汇总

| 表 | 主键 | 其他列与引用 |
|---|---|---|
| Employee | eid | name,bdate,addr,sex,salary；dno→Department；super_id→Employee |
| Department | dnumber | dname；mgr_id→Employee（唯一且非空）；mgr_start_date |
| Project | pnumber | pname,plocation；dnum→Department |
| Dependent | (eid,dependent_name) | sex,bdate,relationship；eid→Employee |
| Works_on | (eid,pnumber) | hours；两列分别引用 Employee、Project |

## 4. 多元联系的映射

为每个非二元联系建表，加入全部参与实体的键及联系属性。无额外约束时，各端键的并集是默认键。

例如 `Work_in(EmpID, DeptID, Location, Since)`，若明确约束“每个员工在每个部门最多有一个工作地点”，则 `(EmpID, DeptID)` 已确定 Location，可成为键。课件“存在 many-to-1 就可用相应实体的主键”应按这个**其他角色组合决定箭头端**的规则理解，不能直接把任意单端键当成整个三元联系的键。

## 5. ISA 层次的两种映射

![Employees 父类与 Hourly_Emps、Contract_Emps 子类](./assets/3_Relational_Model_p51_2.jpg)

### 方法 A：父类、各子类分别建表（通用）

```text
Employee(id 主键, name, address)
HourlyEmp(id 主键且外键→Employee, hours_worked, hours_wages)
ContractEmp(id 主键且外键→Employee, contract_id)
```

共性属性只存一次，支持部分覆盖及重叠。查询子类的完整信息需与父类连接；额外的覆盖、互斥约束仍需检查。

### 方法 B：只为具体子类建表

```text
HourlyEmp(id 主键, name, address, hours_worked, hours_wages)
ContractEmp(id 主键, name, address, contract_id)
```

必须**完全覆盖**，否则既不属于任何子类的员工无处保存。子类允许重叠时，共性属性会重复，需维持跨表一致性和共同 ID 的身份语义；若互斥且覆盖，结构较简单。查询所有员工往往需要合并子类结果。

## 6. 本章小结

ER 映射不是只决定“建几张表”，还要决定“键放哪里、哪些列唯一／非空、哪些约束不能靠外键单独保证”。多值属性、弱实体与 M:N 是最容易遗漏独立表或组合键的情况。

## 7. 自测题（自编）

> [!question] 1. 外键放置
> 一个学院有多名学生，每名学生必须且只能属于一个学院。Student(SID,Name)、College(CID,CName) 应如何表达联系？
> **答案**：Student 加 CID，外键引用 College，且 NOT NULL；不要给 Student.CID 加 UNIQUE。

> [!question] 2. 一对一约束
> Person 与 Passport 为 1:1，允许人没有护照，每本护照必须属于一个人。把 PersonID 放 Passport 中时需哪些约束？
> **答案**：外键引用 Person；NOT NULL 保证每护照有主人；UNIQUE 保证每人至多一本。

> [!question] 3. 多值属性
> Employee 的键为 eid，每名员工可保存多个 phone，单个号码允许被不同员工共享。应建什么表、什么主键？
> **答案**：Phone(eid,phone)，组合主键 (eid,phone)，eid 为外键。phone 不应单独唯一。

> [!question] 4. 层次映射
> 某 Employee 可以既不是 HourlyEmp 也不是 ContractEmp。能否只建这两个子类表并删除父类表？
> **答案**：不能，该层次不完全覆盖，非子类员工会丢失。

相关章节：[[2_ER_diagram_笔记]] · [[4_relational_Algebra_笔记]] · [[5_SQL_笔记]] · [[6_Functional_Dependency_笔记]]
