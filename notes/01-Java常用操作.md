# 01 Java 常用操作

[← 返回总书签](../README.md)

<a id="index"></a>

**本页书签**

- [数组、字符串和集合的长度与区间](#length-and-ranges)
- [比较对象身份与字符串内容](#identity-and-equality)
- [把 int 数组转为可变 List](#array-list-conversion)
- [把 List 转 Map 并处理重复键](#duplicate-map-keys)
- [按字符频率排序并保留同频顺序](#frequency-sort)
- [按索引、次序、范围和并发需求选择集合](#choose-collection)

---

<a id="length-and-ranges"></a>

## 数组、字符串和集合的长度与区间

数组用 `length`，字符串用 `length()`，集合用 `size()`。`substring(from,to)`、`copyOfRange(a,from,to)` 都按左闭右开理解；合法的右边界可以等于长度。

```java
int[] a = {10, 20, 30};
String s = "Java";
List<Integer> list = List.of(1, 2);
System.out.println(a.length);       // 3
System.out.println(s.length());     // 4
System.out.println(list.size());    // 2
System.out.println(s.substring(1, 3)); // av
```

**注意**

- `char` 是 UTF-16 单元，一个补充字符可能占两个 char；按 Unicode 码点处理时用 `codePoints()`。
- 调用成员前先确认对象非 null。

<a id="identity-and-equality"></a>

## 比较对象身份与字符串内容

引用的 `==` 比较是否为同一对象，`String.equals` 比较内容。普通对象没有重写 equals 时仍使用身份语义。

```java
String a = new String("abc");
String b = new String("abc");
System.out.println(a == b);       // false
System.out.println(a.equals(b));  // true
System.out.println(Objects.equals(null, b)); // false
```

**注意**

- 字符串池和装箱缓存会影响某些身份比较现象，不能用它们代替值相等规则。
- 相等对象必须具有相同 hashCode；作为哈希键的字段不要在入表后改变。

<a id="array-list-conversion"></a>

## 把 int 数组转为可变 List

`int[]` 需要逐个装箱。`Arrays.asList(intArray)` 把整个数组当成一个元素，得到的不是整数列表。

```java
public static List<Integer> box(int[] a) {
    return Arrays.stream(a).boxed().collect(Collectors.toCollection(ArrayList::new));
}
```

**手算与自测**：`[1,2,3]` 转换后追加 4，列表为 `[1,2,3,4]`，原数组保持原样。

**注意**

- `Arrays.asList(T[])` 是固定大小且与原数组关联的视图。
- `List.of` 不可修改且不接受 null；`Stream.toList()` 也不可修改，不承诺具体实现类型。
- 需要明确的可变集合时使用 `toCollection(ArrayList::new)`。

<a id="duplicate-map-keys"></a>

## 把 List 转 Map 并处理重复键

转 Map 前先决定重复键是拒绝、覆盖还是合并。这里按 name 合并 amount，保留键首次出现顺序，整数求和溢出时报错。

```java
public record Item(String name, int amount) {}

public static Map<String, Integer> sumByName(List<Item> items) {
    return items.stream()
            .collect(
                    Collectors.toMap(
                            Item::name, Item::amount, Math::addExact, LinkedHashMap::new));
}
```

**手算与自测**：`[(a,1),(b,2),(a,3)]` 得到 `{a=4,b=2}`。

**注意**

- 省略合并规则时，重复键通常会抛异常。
- 用 LinkedHashMap 是为了可预测的遍历顺序，与查找键的哈希语义是两件事。

<a id="frequency-sort"></a>

## 按字符频率排序并保留同频顺序

先统计码点出现次数，再按频率降序稳定排序。同频时保持首次出现顺序，所以统计容器使用 LinkedHashMap。

```java
public static List<String> byFrequency(String text) {
    Map<String, Integer> counts = new LinkedHashMap<>();
    text.codePoints()
            .forEach(cp -> counts.merge(new String(Character.toChars(cp)), 1, Integer::sum));
    return counts.entrySet().stream()
            .sorted(Map.Entry.<String, Integer>comparingByValue().reversed())
            .map(Map.Entry::getKey)
            .toList();
}
```

**手算与自测**：`abbabb` 中 b 出现 4 次、a 出现 2 次，得到 `[b,a]`。

**注意**

- 这里返回不同字符的排序列表，没有把字符按次数重新拼成长串。
- `codePoints()` 与 char 下标算法处理补充字符的单位不同。

<a id="choose-collection"></a>

## 按索引、次序、范围和并发需求选择集合

| 需求 | 集合 | 需要记住 |
| --- | --- | --- |
| 随机索引、尾部追加 | ArrayList | 中间插入删除通常要移动元素 |
| 栈、双端队列 | ArrayDeque | 不接受 null，区分抛错和返回空的读取方法 |
| 按键定位 | HashMap | 不保证迭代顺序，非线程安全 |
| 插入或访问顺序 | LinkedHashMap | accessOrder=true 时 get 也可能改变顺序 |
| 排序键与范围查询 | TreeMap | 按比较规则确定键次序 |
| 并发键更新 | ConcurrentHashMap | 单键原子更新不等于多键事务 |

比较器使用 `Integer.compare(a,b)` 或 `Comparator.comparingInt`，避免 `a-b` 的溢出。

**注意**

- 访问顺序与淘汰策略见[手写 LRU](11-缓存与数据结构设计.md#lru-cache)。
- 并发计数使用[原子 merge](12-并发与线程协作.md#concurrent-map-count)。

[返回总书签](../README.md) · [回到本页书签](#index)
