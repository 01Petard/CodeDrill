# Java 复习笔记

本笔记用于复习回忆、整理思路和动手重写。正文分为编号文档，每份文档开头都有直达具体问题的书签。

| 编号笔记 | 常用内容书签 |
| --- | --- |
| [01 Java 常用操作](notes/01-Java常用操作.md) | [把 int 数组转为可变 List](notes/01-Java常用操作.md#array-list-conversion) · [把 List 转 Map 并处理重复键](notes/01-Java常用操作.md#duplicate-map-keys) |
| [02 数组与字符串](notes/02-数组与字符串.md) | [反转数组](notes/02-数组与字符串.md#reverse-array) · [寻找最长回文子串](notes/02-数组与字符串.md#longest-palindrome-substring) |
| [03 链表](notes/03-链表.md) | [反转单链表](notes/03-链表.md#reverse-linked-list) · [寻找链表环入口](notes/03-链表.md#linked-cycle-entry) |
| [04 栈、队列与堆](notes/04-栈队列与堆.md) | [用两个栈实现队列](notes/04-栈队列与堆.md#queue-with-two-stacks) · [用大小为 k 的堆寻找 TopK](notes/04-栈队列与堆.md#top-k) |
| [05 查找与排序](notes/05-查找与排序.md) | [查找第一个大于等于目标值的位置](notes/05-查找与排序.md#lower-bound) · [查找第一个严格大于目标值的位置](notes/05-查找与排序.md#upper-bound) |
| [06 窗口与前缀和](notes/06-窗口与前缀和.md) | [寻找无重复字符的最长子串](notes/06-窗口与前缀和.md#unique-substring) · [寻找包含全部目标字符的最短子串](notes/06-窗口与前缀和.md#minimum-cover) |
| [07 树与图](notes/07-树与图.md) | [用显式栈进行二叉树中序遍历](notes/07-树与图.md#inorder-iterative) · [用 DFS 遍历含环图](notes/07-树与图.md#dfs-graph) |
| [08 搜索与回溯](notes/08-搜索与回溯.md) | [生成不重复的全排列](notes/08-搜索与回溯.md#permutations) · [求解 N 皇后](notes/08-搜索与回溯.md#n-queens) |
| [09 动态规划](notes/09-动态规划.md) | [求最大连续子数组和及左右边界](notes/09-动态规划.md#maximum-subarray) · [0/1 背包：为什么容量倒序遍历](notes/09-动态规划.md#zero-one-knapsack) |
| [10 贪心与数学](notes/10-贪心与数学.md) | [求到达末尾的最少跳跃次数](notes/10-贪心与数学.md#minimum-jumps) · [合并相交的闭区间](notes/10-贪心与数学.md#merge-intervals) |
| [11 缓存与数据结构设计](notes/11-缓存与数据结构设计.md) | [手写 LRU：哈希表与双向链表](notes/11-缓存与数据结构设计.md#lru-cache) · [手写 LFU：频率分桶与同频 LRU](notes/11-缓存与数据结构设计.md#lfu-cache) |
| [12 并发与线程协作](notes/12-并发与线程协作.md) | [三个线程交替打印 ABC](notes/12-并发与线程协作.md#print-abc) · [用有界队列协调生产与消费](notes/12-并发与线程协作.md#producer-consumer) |
| [13 IO 与常见手写场景](notes/13-IO与常见手写场景.md) | [分别用 BIO 和 NIO 完成一次回声通信](notes/13-IO与常见手写场景.md#echo-bio-nio) · [把经纬度按 GeoHash 位交织编码](notes/13-IO与常见手写场景.md#geohash-encoding) |
| [14 易错与自测](notes/14-易错与自测.md) | [区分子数组、子串、子序列与数值连续](notes/14-易错与自测.md#subarray-subsequence) · [检查空输入、下标、修改输入与整数溢出](notes/14-易错与自测.md#boundary-overflow) |
| [15 来源与待核对内容](notes/15-来源与待核对内容.md) | [保留原题意尚待核对的笔试与模式片段](notes/15-来源与待核对内容.md#unconfirmed-interviews) · [查看对应算法原文与 Java API 合约](notes/15-来源与待核对内容.md#references) |

**代码阅读约定**

- 算法以方法片段为主，可放入自己的练习类并按需引入`java.util.*`、``java.util.stream.*`，随机示例使用 `java.util.random.RandomGenerator`。

- 链表与树的节点定义放在对应文档开头。

- 缓存、并发、IO 等给出独立完整类，使用 Java 17。
- 含 main 的类可另存为同名 .java 文件，用 javac / java 直接运行。
