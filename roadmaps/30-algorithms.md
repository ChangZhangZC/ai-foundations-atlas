# A · Algorithms & Coding 三级知识地图

A01–A16 为独立算法与编程路线，兼顾 1–2 个月笔试与长期 L3 独立实现。由原 F12、F01.04 及 ACM 专项扩展，F01/F05/F11 通用知识仅引用，不复制。P0 核心、P1 扩展，不表示学习完成；个人验证见 [A 进度](../progress/ALGORITHMS.md)，教学遵循 [总规则](../LEARNING_RULES.md)。

## 模块导航

| 编号 | 模块 | 优先级 | 先修（可按需穿插） | 入口 |
| --- | --- | --- | --- | --- |
| A01 | Python 编程实践 | P0 | F01：语法、容器、函数与 I/O；A02 可并行 | [模块首页](../notes/30-algorithms/01-python-practice/README.md) |
| A02 | 算法分析基础 | P0 | A01 基本循环 | [模块首页](../notes/30-algorithms/02-complexity/README.md) |
| A03 | 数组与字符串 | P0 | A01–A02 | [模块首页](../notes/30-algorithms/03-arrays-strings/README.md) |
| A04 | 哈希表 | P0 | A03 | [模块首页](../notes/30-algorithms/04-hashing/README.md) |
| A05 | 排序与二分查找 | P0 | A02–A03 | [模块首页](../notes/30-algorithms/05-sorting-binary-search/README.md) |
| A06 | 双指针与滑动窗口 | P0 | A03–A05 基础 | [模块首页](../notes/30-algorithms/06-two-pointers-windows/README.md) |
| A07 | 前缀和与差分 | P0 | A03–A04 | [模块首页](../notes/30-algorithms/07-prefix-difference/README.md) |
| A08 | 链表、栈与队列 | P0 | A01–A03 | [模块首页](../notes/30-algorithms/08-linear-structures/README.md) |
| A09 | 递归与回溯 | P0 | A02–A03 | [模块首页](../notes/30-algorithms/09-recursion-backtracking/README.md) |
| A10 | 树与堆 | P0 | A08–A09 基础 | [模块首页](../notes/30-algorithms/10-trees-heaps/README.md) |
| A11 | 图论 | P0 | A08–A10 基础 | [模块首页](../notes/30-algorithms/11-graphs/README.md) |
| A12 | 贪心算法 | P0 | A05、A02 | [模块首页](../notes/30-algorithms/12-greedy/README.md) |
| A13 | 动态规划 | P0 | A02、A09 | [模块首页](../notes/30-algorithms/13-dynamic-programming/README.md) |
| A14 | 数学与进阶算法 | P1 | A02–A13 按需 | [模块首页](../notes/30-algorithms/14-advanced-algorithms/README.md) |
| A15 | 综合机考训练 | P0 | A01 起贯穿；按已学内容选题 | [模块首页](../notes/30-algorithms/15-mock-exams/README.md) |
| A16 | 工程编程与代码设计 | P0 | F01/F11；A01–A03；按项目穿插 | [模块首页](../notes/30-algorithms/16-software-engineering/README.md) |

## 近期第一优先级：Hot 100

从 2026-12-17 起以 [LeetCode Hot 100](https://leetcode.cn/studyplan/top-100-liked/) Easy/Medium 为主，Hard 暂缓。保留 A01–A16 长期编号。跳过简单 Python 入门，在题目中诊断 A01/A02。顺序：哈希（LC1、49、128）→ 双指针（283、11、15）→ 滑窗与前缀和 → 数组矩阵 → 排序二分 → 链表 → 栈队列堆 → 树与递归 → 图搜索 → 回溯 → 贪心 → DP。每周穿插 ACM，五节验证后综合复习。8 周为首轮参考，不保证全部熟练；根据独立表现延长。逐题状态见 [A 进度](../progress/ALGORITHMS.md)。

## 原长期学习安排（参考）

推荐先诊断 A01 独立编程能力，F01 已验证的四课不重讲；按需继续 F01-05 及 F 的五课复习，两条计数独立。A01–A07 优先，随后 A08–A13；A15 持续穿插，A14 按需，A16 长期并行。

### 短期参考：8 周（每日约 2 小时、每周 6 天，共约 96 小时）

| 周 | 重点 |
| --- | --- |
| 1 | A01、A02：Python、ACM、复杂度与诊断 |
| 2 | A03、A04：数组、字符串、哈希 |
| 3 | A05、A06：排序、二分、双指针 |
| 4 | A06、A07：窗口、前缀和、差分；A15 综合 |
| 5 | A08、A09、A10：栈队列、递归、树基础 |
| 6 | A09、A11、A12：回溯、搜索、贪心 |
| 7 | A13：动态规划入门 |
| 8 | A15：限时混合题、错题复测、薄弱点 |

参考目标：60–80 道代表性新题、4–6 次模拟（含阶段练习），根据诊断调整，不以刷题数量代替独立能力。每日参考：20 分钟复习、30 分钟新知识、45 分钟独立编程、15 分钟调试、10 分钟复盘。时间不足优先 A01–A07 与 A15，不强制八周覆盖全部 P0。

长期：补全图论、树、DP 与 A14，增加 A16 小项目、独立测试和重构。以 Python 为主，不并行强制 C++。

## 三级知识清单

### A01 · Python 编程实践（P0）

[进入模块](../notes/30-algorithms/01-python-practice/README.md)

#### A01.01 题目抽象

- [ ] 题目抽象、输入输出、变量与循环状态

#### A01.02 ACM 单行

- [ ] ACM 单行、多行、首行计数、EOF、多测试例

#### A01.03 列表

- [ ] 列表、字典、集合与字符串操作；索引、切片、边界

#### A01.04 函数拆解

- [ ] 函数拆解、读题、手动推演、异常与调试

### A02 · 算法分析基础（P0）

[进入模块](../notes/30-algorithms/02-complexity/README.md)

#### A02.01 输入规模与约束

- [ ] 输入规模与约束、暴力枚举

#### A02.02 时间/空间复杂度

- [ ] 时间/空间复杂度、O(1)/O(log n)/O(n)/O(n log n)/O(n²)

#### A02.03 最好

- [ ] 最好、最坏、平均与摊还复杂度；Python 操作成本

#### A02.04 正确性

- [ ] 正确性、循环不变量、边界与反例

### A03 · 数组与字符串（P0）

[进入模块](../notes/30-algorithms/03-arrays-strings/README.md)

#### A03.01 一维数组遍历

- [ ] 一维数组遍历、计数与状态维护

#### A03.02 二维矩阵

- [ ] 二维矩阵、坐标、方向与模拟

#### A03.03 字符串扫描

- [ ] 字符串扫描、切片、拼接与解析

#### A03.04 原地操作

- [ ] 原地操作、重复值、空输入和越界

### A04 · 哈希表（P0）

[进入模块](../notes/30-algorithms/04-hashing/README.md)

#### A04.01 dict/set 查询与更新

- [ ] dict/set 查询与更新；平均复杂度与碰撞概念

#### A04.02 频率统计

- [ ] 频率统计、去重、映射、补数查找

#### A04.03 分组

- [ ] 分组、键设计与可哈希性

### A05 · 排序与二分查找（P0）

[进入模块](../notes/30-algorithms/05-sorting-binary-search/README.md)

#### A05.01 Python sorted/sort

- [ ] Python sorted/sort、key、稳定性

#### A05.02 插入

- [ ] 插入、选择、归并、快速排序原理与复杂度

#### A05.03 二分区间

- [ ] 二分区间、不变量、lower/upper bound、bisect

#### A05.04 二分答案及单调性条件

- [ ] 二分答案及单调性条件

### A06 · 双指针与滑动窗口（P0）

[进入模块](../notes/30-algorithms/06-two-pointers-windows/README.md)

#### A06.01 对撞指针

- [ ] 对撞指针、有序数组、去重

#### A06.02 快慢指针

- [ ] 快慢指针、原地压缩

#### A06.03 定长窗口

- [ ] 定长窗口、变长窗口、频率维护

#### A06.04 适用条件

- [ ] 适用条件、收缩规则、负数反例

### A07 · 前缀和与差分（P0）

[进入模块](../notes/30-algorithms/07-prefix-difference/README.md)

#### A07.01 一维前缀和

- [ ] 一维前缀和、区间与下标约定

#### A07.02 二维前缀和与容斥

- [ ] 二维前缀和与容斥

#### A07.03 前缀和加哈希

- [ ] 前缀和加哈希、差分与区间更新

### A08 · 链表、栈与队列（P0）

[进入模块](../notes/30-algorithms/08-linear-structures/README.md)

#### A08.01 链表节点

- [ ] 链表节点、反转、快慢指针

#### A08.02 栈

- [ ] 栈、括号匹配、单调栈

#### A08.03 deque

- [ ] deque、队列、单调队列

#### A08.04 操作成本与边界

- [ ] 操作成本与边界

### A09 · 递归与回溯（P0）

[进入模块](../notes/30-algorithms/09-recursion-backtracking/README.md)

#### A09.01 递归基例

- [ ] 递归基例、调用栈、递归树

#### A09.02 子集

- [ ] 子集、排列、组合

#### A09.03 路径状态

- [ ] 路径状态、撤销、去重与剪枝

### A10 · 树与堆（P0）

[进入模块](../notes/30-algorithms/10-trees-heaps/README.md)

#### A10.01 二叉树

- [ ] 二叉树、BST、递归与迭代遍历

#### A10.02 层序遍历

- [ ] 层序遍历、深度、路径、LCA 基础

#### A10.03 堆

- [ ] 堆、heapq、Top K、优先队列

#### A10.04 Trie 前缀树

- [ ] Trie 前缀树

### A11 · 图论（P0）

[进入模块](../notes/30-algorithms/11-graphs/README.md)

#### A11.01 邻接表/矩阵

- [ ] 邻接表/矩阵、访问标记、连通性

#### A11.02 DFS/BFS

- [ ] DFS/BFS、网格图与无权最短路

#### A11.03 并查集

- [ ] 并查集、路径压缩与按秩/大小合并

#### A11.04 Dijkstra 非负权最短路

- [ ] Dijkstra 非负权最短路、拓扑排序与环检测

### A12 · 贪心算法（P0）

[进入模块](../notes/30-algorithms/12-greedy/README.md)

#### A12.01 局部选择

- [ ] 局部选择、全局目标与反例

#### A12.02 区间调度

- [ ] 区间调度、排序贪心

#### A12.03 交换论证

- [ ] 交换论证、正确性与 DP 对比

### A13 · 动态规划（P0）

[进入模块](../notes/30-algorithms/13-dynamic-programming/README.md)

#### A13.01 状态

- [ ] 状态、转移、初始化、遍历顺序

#### A13.02 记忆化搜索与自底向上

- [ ] 记忆化搜索与自底向上

#### A13.03 线性 DP

- [ ] 线性 DP、网格路径、子序列

#### A13.04 0/1 背包

- [ ] 0/1 背包、完全背包、空间优化

### A14 · 数学与进阶算法（P1）

[进入模块](../notes/30-algorithms/14-advanced-algorithms/README.md)

#### A14.01 整除

- [ ] 整除、试除、质因数分解、筛法、gcd/lcm

#### A14.02 位运算

- [ ] 位运算、计数、组合基础

#### A14.03 KMP

- [ ] KMP、树状数组、线段树

#### A14.04 进阶内容按岗位和基础选学

- [ ] 进阶内容按岗位和基础选学

### A15 · 综合机考训练（P0）

[进入模块](../notes/30-algorithms/15-mock-exams/README.md)

#### A15.01 ACM 标准输入

- [ ] ACM 标准输入、输出格式、标准库与多测试例

#### A15.02 限时混合题

- [ ] 限时混合题、暴力解与优化、部分得分策略

#### A15.03 真实边界测试

- [ ] 真实边界测试、超时诊断、错题变式复测

#### A15.04 已授权真题复盘

- [ ] 已授权真题复盘；独立作答与提示记录

### A16 · 工程编程与代码设计（P0）

[进入模块](../notes/30-algorithms/16-software-engineering/README.md)

#### A16.01 需求拆解

- [ ] 需求拆解、函数与类、接口与模块边界

#### A16.02 文件数据处理

- [ ] 文件数据处理、异常、日志、类型与配置

#### A16.03 assert/单元测试

- [ ] assert/单元测试、调试、重构、性能分析

#### A16.04 小型 Python package

- [ ] 小型 Python package、Dataset/Sampler、队列与 Robot Adapter 实践

关联：[共享基础](00-shared.md) · [算法实践](../practice/algorithms/README.md) · [真题库](../exam-papers/README.md) · [参考资料](../REFERENCES.md)
