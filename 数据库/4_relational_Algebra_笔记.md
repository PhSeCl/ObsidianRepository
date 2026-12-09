---
title: 关系代数
tags: [数据库, 关系代数, 查询]
source: 'F:\课件\数据库\4 relational Algebra.pdf'
date: 2026-11-12
course: 数据库
---

# 关系代数

> [!summary] 本章定位
> 关系代数用运算的组合描述查询过程，是 SQL、执行计划和优化的基础。关系演算侧重声明“要什么”，关系代数侧重“如何通过关系运算得到”。每个运算输入和输出都是关系，因此可嵌套。
> 本课件可提取位图仅有重复模板和运算符碎片，无可用知识示意图；以下把原表重建为可检索表格，并用运算流程解释难点。

## 1. 运算速查

| 运算 | 记号 | 行／列变化 | 主要条件 |
|---|---|---|---|
| 选择 Selection | $\sigma_c(R)$ | 筛行，模式不变 | 条件引用输入属性 |
| 投影 Projection | $\pi_L(R)$ | 保留列，并消重 | L 为属性列表 |
| 并 Union | $R\cup S$ | 任一关系中的元组 | 两输入可求并 |
| 差 Difference | $R-S$ | 在 R 但不在 S | 可求并，方向重要 |
| 笛卡尔积 Product | $R\times S$ | 所有元组两两组合 | 同名属性先区分 |
| 重命名 Rename | $\rho_{S(B_1,\ldots,B_n)}(R)$ | 内容不变，改名 | 自连接时尤其重要 |
| 交 Intersection | $R\cap S$ | 两输入共有元组 | 可由 $R-(R-S)$ 表达 |
| 连接 Join | $R\bowtie_c S$ | 组合后按条件筛选 | $\sigma_c(R\times S)$ |
| 除 Division | $A(X,Y)\div B(Y)$ | 找覆盖所有 B.Y 的 X | 表达“所有”量词 |

基本代数采用**集合语义**：没有重复元组。SQL 的 SELECT 默认采用多重集语义，投影对应 SELECT DISTINCT 才具有相同消重效果。集合运算要求列数相同，对应列域兼容；属性名称不一致时先重命名。

## 2. 选择与投影：先理解输入模式

课件 Plane 原始数据：

| Maker | Model_No |
|---|---|
| Airbus | A310 |
| Airbus | A320 |
| Airbus | A330 |
| Airbus | A340 |
| MD | DC10 |
| MD | DC9 |

> [!example] 课件运算例（完整输入见上表）
> 计算 $\pi_{Maker}(Plane)$、$\sigma_{Maker='MD'}(Plane)$，以及 $\pi_{Model\_No}(\sigma_{Maker='MD'}(Plane))$。

答案分别为：Maker 集合 `{Airbus, MD}`；两行 `(MD,DC10)、(MD,DC9)`；Model_No 集合 `{DC10,DC9}`。

```text
Plane 六行两列
  ↓ σ Maker='MD'：保留满足条件的行
两行两列：(MD,DC10)、(MD,DC9)
  ↓ π Model_No：删除 Maker 并消重
两行一列：DC10、DC9
```

选择条件可使用属性或常数与 $<,>,=,\ne$ 等比较，复合条件以 $\land$（AND）、$\lor$（OR）、$\neg$（NOT）组合。若先投影删掉 Maker，再尝试按 Maker 选择，表达式便不合法。

## 3. 集合运算例

> [!example] 课件并、差、交（完整数据）
> Plane1 为上节六行；Plane2 为 `(Boeing,B727)、(Boeing,B747)、(Boeing,B757)、(MD,DC10)、(MD,DC9)`。计算 Plane1∪Plane2、Plane1−Plane2、Plane1∩Plane2。

- 并：Airbus 四行、Boeing 三行、MD 两行，共 **9 行**；MD 公共行只保留一次。
- 差：Airbus 的 A310、A320、A330、A340，共 **4 行**。
- 交：MD 的 DC10、DC9，共 **2 行**。

$R-S$ 一般不等于 $S-R$。集合运算按**整行**判断，而不是只比较某个属性。

## 4. 笛卡尔积与连接

若 R 有 m 行、p 列，S 有 n 行、q 列，则乘积有 $mn$ 行、$p+q$ 列。它不自动判断业务关联；连接是在乘积上加条件：

$$R\bowtie_c S=\sigma_c(R\times S).$$

| 类型 | 条件与输出 |
|---|---|
| θ 连接 | 任意合法比较条件，可含不等式 |
| 等值连接 Equijoin | 条件为相应属性相等；通常仍保留两侧列 |
| 自然连接 Natural Join | 所有同名属性均相等，并合并这些同名列 |

> [!warning] 课件术语修正
> 课件说“等值连接和自然连接都会去掉重复列”。严格说，自动合并同名连接列的是自然连接；一般等值连接本质仍是选择后的乘积，保留两列，除非另做投影或采用 USING 等特定语法。自然连接还会匹配**全部**同名列，不能只假定匹配某个想要的列。

### 4.1 Can_fly 与 Plane 的完整连接例

> [!example] 原题输入与要求
> Can_fly(Emp_No,Model_No) 为下表；Plane(Maker,Model_No) 为第二张表。求按 Model_No 的自然连接，并说明和笛卡尔积的行数区别。

| Emp_No | Model_No |
|---:|---|
| 1001 | B727 |
| 1001 | B747 |
| 1001 | DC10 |
| 1002 | A320 |
| 1002 | A340 |
| 1002 | B757 |
| 1002 | DC9 |
| 1003 | A310 |
| 1003 | DC9 |

| Maker | Model_No |
|---|---|
| Airbus | A310 |
| Airbus | A320 |
| Airbus | A330 |
| Airbus | A340 |
| Boeing | B727 |
| Boeing | B747 |
| Boeing | B757 |
| MD | DC10 |
| MD | DC9 |

乘积为 $9\times9=81$ 行；每个 Can_fly 型号在 Plane 中恰好匹配一行，连接结果如下：

| Emp_No | Model_No | Maker |
|---:|---|---|
| 1001 | B727 | Boeing |
| 1001 | B747 | Boeing |
| 1001 | DC10 | MD |
| 1002 | A320 | Airbus |
| 1002 | A340 | Airbus |
| 1002 | B757 | Boeing |
| 1002 | DC9 | MD |
| 1003 | A310 | Airbus |
| 1003 | DC9 | MD |

### 4.2 自连接与重命名

重命名仅改关系名或属性名，不改数据。课件如把 Employee.Name 改为 Staff.Family_Name、Salary 改为 Gross_Salary。一个表自连接时要先分成不同角色，避免属性名歧义。

> [!example] 课件转机题（完整条件）
> Flight 表如下，把它分别重命名为 F1、F2。连接条件为 `F1.Dest=F2.Origin AND F1.Arr_Time<F2.Dep_Time`。求可衔接航班对；再加条件 `F1.Origin<>F2.Dest` 后结果如何？假定表中时间处于同一日、同一比较时区，不另要求最短转机时间。

| Num | Origin | Dest | Dep_Time | Arr_Time |
|---:|---|---|---|---|
| 334 | ORD | MIA | 12:00 | 14:14 |
| 335 | MIA | ORD | 15:00 | 17:14 |
| 336 | ORD | MIA | 18:00 | 20:14 |
| 337 | MIA | ORD | 20:30 | 23:53 |
| 394 | DFW | MIA | 19:00 | 21:30 |
| 395 | MIA | DFW | 21:00 | 23:43 |

原结果六对：**(334,335)、(334,337)、(334,395)、(335,336)、(336,337)、(336,395)**。增加条件排除回到出发地的往返组合，仅剩 **(334,395)、(336,395)**。394 到 MIA 已是 21:30，赶不上 21:00 的 395。上述结果已用枚举计算核验。

## 5. 除法：覆盖“所有”要求

$$A(X,Y)\div B(Y)=\{x\in\pi_X(A)\mid \forall y\in B,\ (x,y)\in A\}.$$

它允许某个 x 拥有额外 Y，要求是**至少包含 B 的全部值**，不是“恰好只拥有 B”。用基本运算表达：

$$A\div B=\pi_X(A)-\pi_X\big((\pi_X(A)\times B)-A\big).$$

```text
候选 X × 要求 Y → 所有应有配对
          − A → 缺失配对
          投影 X → 至少缺一项的不合格 X
候选 X − 不合格 X → 覆盖全部要求的 X
```

> [!example] 课件选课除法（完整输入）
> Take(sid,cid) 与 Course 如下。① 除数仅有课程 231、170，求选过全部这两门课的学生；② Course 中由 SAI 开设的所有课都要选过，结果是什么？

| sid | cid |
|---:|---|
| 1 | 231 |
| 1 | 170 |
| 1 | 111 |
| 1 | 001 |
| 2 | 231 |
| 2 | 001 |
| 3 | 170 |
| 4 | 231 |
| 4 | 170 |

| cid | dept |
|---|---|
| 231 | SAI |
| 170 | SAI |
| 001 | SS |
| 111 | SS |
| 123 | SAI |

① 结果 `{1,4}`；1 多选了 111、001 不影响。② 除数是 $\pi_{cid}(\sigma_{dept='SAI'}(Course))=\{231,170,123\}$，没有人选过 123，所以结果为**空集**。课件第一小例除数表头误写 sid，应为 cid。

若 B 为空，则按上述候选域定义结果为 $\pi_X(A)$，因为没有任何要求会被违反；若要包括完全不在 A 中的学生，须另以 Student 表定义候选全集。

## 6. 外连接与 NULL

普通内连接只保留匹配元组。左外连接额外保留左表未匹配行，右表属性补 NULL；右外连接反之；全外连接保留双方未匹配行。

> [!example] 课件外连接（完整输入）
> Loan 与 Borrower 下表按 loan-number 连接，分别求内、左外、右外、全外连接。

| branch-name | loan-number | amount |
|---|---|---:|
| Downtown | L-170 | 3000 |
| Perryridge | L-260 | 1700 |
| Redwood | L-230 | 4000 |

| cust-name | loan-number |
|---|---|
| Jones | L-170 |
| Smith | L-230 |
| Hayes | L-155 |

下表用合并后的 loan-number 展示全外连接，其子集即可给出其他三种结果：

| loan-number | branch-name | amount | cust-name | 包含于 |
|---|---|---:|---|---|
| L-170 | Downtown | 3000 | Jones | 内、左、右、全 |
| L-230 | Redwood | 4000 | Smith | 内、左、右、全 |
| L-260 | Perryridge | 1700 | NULL | 左、全 |
| L-155 | NULL | NULL | Hayes | 右、全 |

该教学数据有 Borrower 引用不存在 Loan 的情形；若实际数据库强制相应外键，这行会被拒绝。

> [!warning] NULL 不等于 FALSE
> 课件说“涉及 NULL 的逻辑表达式都为 false”，应改为 SQL 的**三值逻辑**。普通 `NULL=5`、`NULL=NULL` 为 UNKNOWN，WHERE 仅保留 TRUE；`IS NULL` 可返回 TRUE。外连接与 WHERE 过滤位置也会影响未匹配行能否保留，详见 [[5_SQL_笔记]]。

## 7. 本章小结

选择筛行，投影取列；连接把相关事实组合；差表达“不存在”，除法表达“所有”。写表达式时从内向外检查每步模式，确保后续所需属性尚未删掉。

## 8. 自测题（自编）

> [!question] 1. 集合投影
> R(A,B)={(1,x),(1,y),(2,x)}。求 πA(R)，以及 σB=x(R)。
> **答案**：πA(R)={1,2}；选择结果为 {(1,x),(2,x)}。

> [!question] 2. 除法
> R(S,C)={(a,1),(a,2),(a,3),(b,1)}，T(C)={1,2}。求 R÷T；把 T 改成空集后又如何？
> **答案**：前者 {a}；空除数时为 πS(R)={a,b}。

> [!question] 3. 自然连接陷阱
> Student(ID,Name,Dept) 与 Teacher(TID,Name,Dept) 做自然连接，会自动比较哪些列？若只想同部门配对，应怎么办？
> **答案**：比较 Name 和 Dept；应显式按 Student.Dept=Teacher.Dept 连接并用别名区分名称。

相关章节：[[3_Relational_Model_笔记]] · [[5_SQL_笔记]] · [[13_Query_processing_笔记]] · [[14_Query_optimization_笔记]]
