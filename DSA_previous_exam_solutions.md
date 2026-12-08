# 历年机考题习题课讲义（2020–2025 期末）

*Updated 2026-12-08 GMT+8*  
*Compiled by Hongfei Yan (2026 Fall)*  
*题目清单：[DSA_previous_exam_questions.md](DSA_previous_exam_questions.md)；六年 30 题汇总练习赛：<http://dsa.openjudge.cn/2026practicer/>*

> 2026/12/06: Qwen4 编程能力评测：数据结构与算法题，https://infomall.zhengmao.ltd/qwen4-eval/
>
> 本讲义覆盖 2020–2025 六次期末机考的全部 30 个题位、28 道不同的题（31202 在 2023、2025 各考一次，21509 在 2020、2024 各考一次），给出思路、易错点和**完整可提交的 Python 代码**。
>
> **代码都已验证**：① 题面样例全部通过；② 22 道题用小数据与暴力解法随机对拍各 150–300 组；③ 在 jensen 上用 `cs101.openjudge.cn` 仓库里的测试数据跑过，24 道题 747 个测试点全部通过；④ **全部 30 个题位都在 OpenJudge 练习赛 [2026practicer](http://dsa.openjudge.cn/2026practicer/) 上以 Python3 提交 AC**（见 1.5 节）。下文「实测」指 jensen 上 Python 3.9 单个测试点的最长耗时。

## 1. 总览

### 1.1 按年份

| 年份 | 题目 | 考点 |
| :-- | :-- | :-- |
| 2025 | 02406 字符串乘方 `Medium` · 30363 动态图连通性 `Medium` · 31202 这也是逆序对? `Medium` · 31806 带禁用词的字符串构造 `Medium` · 31807 哈夫曼树 I `Tough` | KMP、并查集、排序+双指针、前缀和+二分、哈夫曼 |
| 2024 | 05414 中根+后根重建二叉树 `Easy` · 01961 前缀中的周期 `Medium` · 21509 序列的中位数 `Medium` · 31808 宇宙文明冲突计数 `Tough` · 1000007 匹配 `Tough` | 树的遍历、KMP、对顶堆、坐标旋转+树状数组、Z 函数 |
| 2023 | 05443 兔子与樱花 `Medium` · 31202 这也是逆序对? `Medium` · 05444 堆栈基本操作 `Easy` · 27351 01最小生成树 `Tough` · 31809 回文子序列 `Medium` | 最短路、排序+双指针、栈模拟、补图 BFS、哈希 |
| 2022 | 05472 求逆序对数 `Medium` · 02804 词典 `Easy` · 31810 循环串 `Tough` · 31811 最小完全图 `Tough` · 31812 平衡二叉树 `Tough` | 归并排序、哈希、KMP 周期、Kruskal、树上 DP |
| 2021 | 括号替换 `Medium` · 01035 拼写检查 `Medium` · 树上求和 `Medium` · 01182 食物链 `Tough` · 魔塔 `Tough` | 栈、字符串、S-表达式解析、带权并查集、动态 MST |
| 2020 | 数字去重 `Easy` · 03702 距离排序 `Easy` · 21509 序列的中位数 `Medium` · 05442 兔子与星空 `Medium` · 21515 电话线路 `Tough` | 哈希、稳定排序、对顶堆、MST、二分+0-1 BFS |

### 1.2 按考点（本讲义的讲解顺序）

| # | 题目 | 年份 | 难度 | 核心算法 | 复杂度 | 实测 / 时限 |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| §2 字符串 | | | | | | |
| 2.1 | 02406 字符串乘方 | 2025 | Medium | KMP 求最小周期 | $O(n)$ | 1.27s / 3s(总) |
| 2.2 | 01961 前缀中的周期 | 2024 | Medium | KMP，对每个前缀求周期 | $O(n)$ | 0.24s / 3s(总) |
| 2.3 | 31810 循环串 | 2022 | Tough | 枚举所有 border → 所有周期 | $O(n)$ | 0.06s / 1s |
| 2.4 | 1000007 匹配 | 2024 | Tough | Z 函数求 LCP + 区间夹逼 | $O(n)$ | 1.15s / 1s* |
| 2.5 | 31806 带禁用词的字符串构造 | 2025 | Medium | 分块长度前缀和 + 二分 | $O((L_A+q)\log L_A)$ | 0.18s / 1s |
| 2.6 | 01035 拼写检查 | 2021 | Medium | 编辑距离为 1 的判定 | $O(q\cdot|D|\cdot L)$ | 0.21s / 2s |
| §3 排序与计数 | | | | | | |
| 3.1 | 05472 求逆序对数 | 2022 | Medium | 归并排序 | $O(n\log n)$ | 0.08s / 0.5s(总) |
| 3.2 | 31202 这也是逆序对? | 2023/2025 | Medium | 变形 $c=a-b$ + 排序双指针 | $O(n\log n)$ | 0.24s / 1s |
| 3.3 | 31808 宇宙文明冲突计数 | 2024 | Tough | 旋转 45° + 树状数组数顺序对 | $O(n\log n)$ | **1.01s / 1s** |
| 3.4 | 21509 序列的中位数 | 2020/2024 | Medium | 对顶堆 | $O(n\log n)$ | 0.12s / 1s |
| 3.5 | 31807 哈夫曼树 I | 2025 | Tough | 同权值成组 + 双队列哈夫曼 | $O(n\log n + n\log\Sigma)$ | **2.56s / 3s** |
| 3.6 | 03702 距离排序 | 2020 | Easy | 稳定排序 | $O(n^2\log n)$ | 0.02s / 1s |
| §4 栈与树 | | | | | | |
| 4.1 | 05444 堆栈基本操作 | 2023 | Easy | 栈模拟 | $O(n)$ | 0.02s / 1s |
| 4.2 | 05414 中根+后根重建二叉树 | 2024 | Easy | 分治（显式栈） | $O(n)$ | 0.02s / 0.5s |
| 4.3 | 31812 平衡二叉树 | 2022 | Tough | 子树大小 + 根到叶的增量累加 | $O(n)$ | 0.11s / 1s |
| 4.4 | 括号替换 | 2021 | Medium | 栈匹配，种类不同计 1 | $O(n)$ | 0.11s / 1s† |
| 4.5 | 树上求和 | 2021 | Medium | 预处理空树 + 分块切词 + 栈 | $O(n)$ | 0.69s / 1s† |
| §5 图 | | | | | | |
| 5.1 | 30363 动态图连通性 | 2025 | Medium | 并查集维护 $\sum\binom{k}{2}$ | $O(q\,\alpha(n))$ | 0.34s / 1s |
| 5.2 | 05443 兔子与樱花 | 2023 | Medium | Floyd + 路径还原 | $O(P^3)$ | 0.02s / 1s |
| 5.3 | 27351 01最小生成树 | 2023 | Tough | 补图连通块数 − 1 | $O(n+m)$ | 0.15s / 1s |
| 5.4 | 31811 最小完全图 | 2022 | Tough | Kruskal 过程中计数 | $O(n\log n)$ | 0.22s / 1s |
| 5.5 | 05442 兔子与星空 | 2020 | Medium | Kruskal | $O(E\log E)$ | 0.02s / 1s |
| 5.6 | 21515 电话线路 | 2020 | Tough | 二分答案 + 0-1 BFS | $O((N+P)\log P)$ | 0.02s / 1s |
| 5.7 | 01182 食物链 | 2021 | Tough | 带权并查集（模 3） | $O(K\,\alpha(N))$ | 0.18s / 1s |
| 5.8 | 魔塔 | 2021 | Tough | 按 v 枚举 + 动态维护 w 的 MST | $O(m\log m + mn)$ | 0.31s / 1s† |
| §6 哈希 | | | | | | |
| 6.1 | 02804 词典 | 2022 | Easy | dict | $O(n)$ | 0.08s / 3s(总) |
| 6.2 | 31809 回文子序列 | 2023 | Medium | 记录首次出现位置 | $O(n)$ | 0.12s / 1s |
| 6.3 | 数字去重 | 2020 | Easy | 集合去重 + 流式读写 | $O(n)$ | **1.00s / 1s**† |

\* 1000007 在 jensen 上的时限是 10s CPU；上游原题 1s，Python 超时，考场上建议用 C++。  
† 这 4 题原先在 cs101 题库与 jensen 上都没有数据，耗时是在 jensen 上跑自造最大规模数据（含构造的最坏情况）测得；2026-12-02 已补数据并发布为 cs101 practice/31844–31847（jensen 私有题 1000012–1000015），参考解均 AC。

**加粗**的两题在 Python 下接近时限：31808 与 31807 考场上建议直接写 C++，或者至少用文中优化过的写法。

**难度标注**：Easy / Medium / Tough。02406、01961、31202、05414、05443、05442、01035 与课程每日选作题单里的标注一致，其余按考场上的思维难度与实现量评定。28 道题中 Easy 5 道、Medium 13 道、Tough 10 道。

### 1.3 习题课安排建议

按两次课、每次约 100 分钟安排：

- **第一次：字符串 + 排序计数**（§2、§3）。主线是「KMP 的 `next` 数组 = border = 周期」，02406 → 01961 → 31810 三题一条线讲下去；再讲 1000007 引出 Z 函数。§3 的主线是「把条件变形成能排序的形式」：05472 → 31202 → 31808。
- **第二次：树 + 图**（§4、§5、§6）。31812、27351、31811 是区分度最高的三题，值得多花时间；05444、05414、05443、02804、31809 属于送分题，可以快速过或留作课后练习。
- **2020、2021 年的题**已按考点并入各章末尾（2.6、3.6、4.4–4.5、5.5–5.8、6.3）。其中 5.6 电话线路（二分答案）、5.7 食物链（带权并查集）、5.8 魔塔（动态 MST）是这两年的重点；数字去重、距离排序可以留作课后练习。

### 1.5 OpenJudge 练习赛提交结果

2026-12-02 用 GMyhf 账号在 <http://dsa.openjudge.cn/2026practicer/> 以 **Python3** 提交本讲义的代码（未使用 PyPy）。「时间」是 OpenJudge 显示的**所有测试点合计**，不是单点耗时。

| 题位 | 题目 | 讲义 | 结果 | 内存 | 时间（合计） | 备注 |
| :-- | :-- | :-- | :-- | --: | --: | :-- |
| 20A | 数字去重 | 6.3 | Accepted | 85956kB | 971ms | 第 1 次 MLE，改为流式读写后 AC |
| 20B | 03702 距离排序 | 3.6 | Accepted | 3648kB | 36ms |  |
| 20C | 21509 序列的中位数 | 3.4 | Accepted | 20644kB | 163ms |  |
| 20D | 05442 兔子与星空 | 5.5 | Accepted | 3668kB | 38ms |  |
| 20E | 21515 电话线路 | 5.6 | Accepted | 4532kB | 44ms |  |
| 21A | 括号替换 | 4.4 | Accepted | 6460kB | 133ms |  |
| 21B | 01035 拼写检查 | 2.6 | Accepted | 5168kB | 563ms |  |
| 21C | 树上求和 | 4.5 | Accepted | 49968kB | 2030ms | MLE → TLE → AC，过程见 4.5 节 |
| 21D | 01182 食物链 | 5.7 | Accepted | 17780kB | 202ms |  |
| 21E | 魔塔 | 5.8 | Accepted | 22256kB | 149ms |  |
| 22A | 31810 循环串 | 2.3 | Accepted | 7816kB | 66ms |  |
| 22B | 05472 求逆序对数 | 3.1 | Accepted | 14632kB | 470ms |  |
| 22C | 31811 最小完全图 | 5.4 | Accepted | 41632kB | 298ms |  |
| 22D | 02804 词典 | 6.1 | Accepted | 46680kB | 167ms |  |
| 22E | 31812 平衡二叉树 | 4.3 | Accepted | 17692kB | 133ms |  |
| 23A | 05443 兔子与樱花 | 5.2 | Accepted | 6640kB | 41ms |  |
| 23B | 31809 回文子序列 | 6.2 | Accepted | 40164kB | 161ms |  |
| 23C | 31202 这也是逆序对? | 3.2 | Accepted | 34084kB | 226ms |  |
| 23D | 05444 堆栈基本操作 | 4.1 | Accepted | 3648kB | 32ms |  |
| 23E | 27351 01最小生成树 | 5.3 | Accepted | 81108kB | 272ms |  |
| 24A | 05414 中根+后根重建二叉树 | 4.2 | Accepted | 3812kB | 37ms |  |
| 24B | 01961 前缀中的周期 | 2.2 | Accepted | 20236kB | 750ms |  |
| 24C | 31808 宇宙文明冲突计数 | 3.3 | Accepted | 82080kB | 1229ms |  |
| 24D | 21509 序列的中位数 | 3.4 | Accepted | 20052kB | 165ms |  |
| 24E | 1000007 匹配 | 2.4 | Accepted | 32496kB | 1512ms |  |
| 25A | 02406 字符串乘方 | 2.1 | Accepted | 50020kB | 1494ms |  |
| 25B | 30363 动态图连通性 | 5.1 | Accepted | 59772kB | 402ms |  |
| 25C | 31806 带禁用词的字符串构造 | 2.5 | Accepted | 24744kB | 228ms |  |
| 25D | 31202 这也是逆序对? | 3.2 | Accepted | 34092kB | 224ms |  |
| 25E | 31807 哈夫曼树 I | 3.5 | Accepted | 79972kB | 3410ms |  |

30 个题位全部 AC。只有 20A、21C 第一次没过，原因都是 **Python 的内存开销**而不是算法错误，改法分别见 6.3、4.5 节。

### 1.4 通用 I/O 模板

```python
import sys
data = sys.stdin.buffer.read().split()   # 一次性读入，比逐行 input() 快很多
```

输出同理：结果放进列表，最后 `print('\n'.join(...))` 一次写出。

---

# 2. 字符串

> 本节的核心事实：对长度为 $n$ 的串 $s$，若最长真 border（既是前缀又是后缀的最长真子串）长度为 $b$，则 $p=n-b$ 是 $s$ 的**最小周期**；所有 border 沿 `next` 链依次得到，每个 border $b'$ 对应一个周期 $n-b'$。而「$s$ 能写成 $A^k$」当且仅当 $p \mid n$。

## 2.1 02406：字符串乘方（2025 · Medium）

<http://cs101.openjudge.cn/practice/02406/> · sol101 参考：<https://fuynaloft.github.io/sol101/oj/02406>

**题意**：多组输入，每行一个串 $s$（$|s|\le10^6$），求最大的 $n$ 使 $s=a^n$。以单独一行 `.` 结尾。

**思路**：求 KMP 的 `next` 数组，最小周期 $p = n - \textit{next}[n-1]$。若 $p\mid n$ 答案是 $n/p$，否则只能是 $s^1$，答案 1。

**为什么 $p\nmid n$ 时答案就是 1？** 若 $s=a^k$（$k\ge2$），则 $|a|$ 是周期；由周期引理，最小周期 $p$ 整除 $|a|$，从而整除 $n$，矛盾。

**易错点**：

- 行末可能有 `\r`，要 `rstrip('\r')`；**不能** `strip()`，因为串由「可打印字符」组成，可能含空格。
- 另一种好写的做法：从小到大枚举 $n$ 的因子 $d$，判断 `s == s[:d] * (n // d)`。字符串比较在 C 层完成，Python 下反而更快。

```python
import sys

def power(s):
    n = len(s)
    nxt = [0] * n                      # nxt[i]：s[:i+1] 的最长真前后缀（border）长度
    k = 0
    for i in range(1, n):
        while k and s[i] != s[k]:
            k = nxt[k - 1]
        if s[i] == s[k]:
            k += 1
        nxt[i] = k
    p = n - nxt[-1]                    # 最小周期
    return n // p if n % p == 0 else 1

out = []
for line in sys.stdin.read().split('\n'):
    s = line.rstrip('\r')
    if s == '.':
        break
    if s:
        out.append(str(power(s)))
print('\n'.join(out))
```

## 2.2 01961：前缀中的周期（2024 · Medium）

<http://cs101.openjudge.cn/practice/01961/> · sol101 参考：<https://fuynaloft.github.io/sol101/oj/01961>

**题意**：对串 $S$ 的每个前缀（长度 $i\ge2$），若它能写成 $A^K$（$K>1$），输出 $i$ 与最大的 $K$。

**思路**：就是 2.1 对**每个前缀**做一遍。长度为 $L=i+1$ 的前缀，border 是 $k=\textit{next}[i]$，最小周期 $L-k$；当 $k>0$ 且 $(L-k)\mid L$ 时输出 $L,\ L/(L-k)$。

**易错点**：

- $k>0$ 的条件不能漏，否则 $L-k=L$ 也整除 $L$，会输出 $K=1$。
- 每组后面要输出一个空行。
- 内存只有 64MB：`next` 用 `array('i')` 存，每组算完立即写出，不要把所有输出攒在一起。
- 用 `bytes` 而不是 `str`：`s[i]` 取出来是 int，比较更快。

```python
import sys
from array import array

def main():
    data = sys.stdin.buffer.read().split()
    write = sys.stdout.write
    pos, case = 0, 0
    while True:
        n = int(data[pos]); pos += 1
        if n == 0:
            break
        s = data[pos]; pos += 1        # bytes，下标取到的是 int，比较更快
        case += 1
        out = ["Test case #%d" % case]
        nxt = array('i', bytes(4 * n)) # 用 array 省内存（本题限 64MB）
        k = 0
        for i in range(1, n):
            c = s[i]
            while k and c != s[k]:
                k = nxt[k - 1]
            if c == s[k]:
                k += 1
            nxt[i] = k
            if k:                      # 前缀长度 L = i+1，最小周期 p = L - k
                L = i + 1
                if L % (L - k) == 0:
                    out.append("%d %d" % (L, L // (L - k)))
        out.append("")
        write('\n'.join(out) + '\n')   # 每组输出完就写出去，不攒着

main()
```

## 2.3 31810：循环串（2022 · Tough）

<http://cs101.openjudge.cn/practice/31810/>

**题意**：在串 $A$（$|A|\le10^5$）的两边添加字符，使它变成 $S^k$（$k\ge2$）。求最少添加多少个字符。

**思路**：设最终串是 $S^k$，$|S|=p$。$A$ 是它的子串，所以 $A$ 必须以 $p$ 为周期（$p\ge n$ 时平凡成立）。反过来，只要 $A$ 有周期 $p$，就能向两边按周期延拓：最终长度取「$p$ 的倍数、$\ge n$、$\ge 2p$」中最小的，即

$$\textit{cost}(p) = \max\left(2p,\ \left\lceil n/p\right\rceil p\right) - n.$$

$p\ge n$ 时最优是 $p=n$，代价 $n$（补成 $AA$）。$p<n$ 的周期正好是 $n-b$，$b$ 取遍所有 border，沿 `next` 链枚举即可。

**注意不是最小周期就最优**：$p\le n/2$ 时代价 $<p$，$p>n/2$ 时代价是 $2p-n$。两段性质不同，所以要枚举**所有**周期取最小值，链长最多 $O(n)$。

样例 `sycstudiosyc`：border 只有 `syc`（长 3），$p=9$，$\max(18,18)-12=6$。

```python
import sys

def main():
    s = sys.stdin.readline().strip()
    n = len(s)
    nxt = [0] * n                      # KMP 前缀函数
    k = 0
    for i in range(1, n):
        while k and s[i] != s[k]:
            k = nxt[k - 1]
        if s[i] == s[k]:
            k += 1
        nxt[i] = k
    best = n                           # 周期 p = n：补成 s+s
    b = nxt[-1]
    while b:                           # 枚举所有 border b，对应周期 p = n - b
        p = n - b
        total = max(2 * p, (n + p - 1) // p * p)   # 至少两段，且长度是 p 的倍数
        best = min(best, total - n)
        b = nxt[b - 1]
    print(best)

main()
```

## 2.4 1000007：匹配（2024 期末 E · Tough）

<https://jensen.zhengmao.ltd/practice/1000007/>（原 2024final/E，OJ 不支持特判，在 jensen 上按唯一输出规则评测）

**题意**：给串 $S$ 和等长 01 串 $P$，构造非空 $T$，使得 $T$ 在 $S$ 中的出现位置**恰好**是 $P$ 中为 1 的位置（$T$ 放不下的位置必须为 0）。无解输出 `-1`。
**输出规则**：$P$ 含 1 时输出**最长**的合法 $T$；$P$ 全 0 时输出 $S$ 后接 `a`。

**思路**：

1. $P$ 全 0：$T=S+\texttt{a}$ 比 $S$ 长，必然不出现。
2. 否则设第一个 1 在 $i_0$，那么 $T$ 一定是 $S[i_0:]$ 的某个前缀，只需确定长度 $L$。
3. 记 $\textit{lcp}_i$ 为 $S[i:]$ 与 $S[i_0:]$ 的最长公共前缀。「$T$ 在位置 $i$ 出现」$\iff \textit{lcp}_i\ge L$。注意 $T$ 放不下的位置自动有 $\textit{lcp}_i\le n-i<L$，不用单独处理。
4. 所以条件就是
   $$\max_{P_i=0}\textit{lcp}_i \;<\; L \;\le\; \min_{P_i=1}\textit{lcp}_i .$$
   取 $L=\min_{P_i=1}\textit{lcp}_i$ 即为最长解；若这个区间为空则无解。

所有 $\textit{lcp}_i$ 用 **Z 函数**一次求出：对 $S[i_0:] + \texttt{\#} + S$ 求 Z 数组，后半段就是 $\textit{lcp}$。

样例 1：$S$=`baaababaab`，1 在位置 3、5。$\textit{lcp}_3=7$，$\textit{lcp}_5=3$，min = 3；0 位置的 lcp 最大为 2（位置 8 的 `ab`）。$2<3$，$T$=`aba`。

```python
import sys

def z_function(s):
    n = len(s)
    z = [0] * n
    z[0] = n
    l = r = 0
    for i in range(1, n):
        if i < r:
            z[i] = min(r - i, z[i - l])
        while i + z[i] < n and s[z[i]] == s[i + z[i]]:
            z[i] += 1
        if i + z[i] > r:
            l, r = i, i + z[i]
    return z

def main():
    data = sys.stdin.buffer.read().split()
    S, P = data[0], data[1]
    n = len(S)
    if b'1' not in P:
        print(S.decode() + 'a')        # 比 S 还长，不可能在 S 中出现
        return
    i0 = P.index(b'1')
    # T 一定是 S[i0:] 的前缀。lcp[i] = S[i:] 与 S[i0:] 的最长公共前缀
    z = z_function(S[i0:] + b'#' + S)
    off = n - i0 + 1
    lo, hi = 0, n                      # 需要 max_{P=0} lcp < L <= min_{P=1} lcp
    for i in range(n):
        v = z[off + i]
        if P[i] == 49:                 # '1'
            if v < hi:
                hi = v
        elif v > lo:
            lo = v
    print(S[i0:i0 + hi].decode() if hi > lo else -1)

main()
```

## 2.5 31806：带禁用词的字符串构造（2025 期末 C · Medium）

<http://cs101.openjudge.cn/practice/31806/>

**题意**：对 $A$ 的每个字符 $A_i$，按顺序与 $B$ 的每个字符 $B_j$ 组成 $A_iB_j$，不在禁用表里的就接到 $C$ 末尾。$q$ 次询问 $C$ 的第 $t$ 个字符。$|A|,|B|\le2\times10^5$，$|C|$ 可达 $8\times10^{10}$，不能真的构造出来。

**思路**：

- $C$ 由一个个「二元组」组成，第 $t$ 个字符属于第 $p=\lfloor t/2\rfloor$ 个二元组；$t$ 为偶数时答案是二元组的第一个字符 $A_i$，奇数时是 $B_j$。
- 固定 $A_i=x$ 时，能接在后面的 $B_j$ 就是「$B$ 删掉所有与 $x$ 构成禁用词的字母」后剩下的串 $F_x$。字母只有 26 个，$F_x$ 至多算 26 次，用 `str.translate` 一次 $O(|B|)$ 完成。
- $A$ 的第 $i$ 段长度是 $|F_{A_i}|$，做前缀和 `pre`，二分找出 $p$ 落在哪一段，段内偏移 $r=p-\textit{pre}[i]$，答案 $F_{A_i}[r]$。

**易错点**：某些段长度为 0。用 `bisect_right(pre, p) - 1` 找「最后一个起点 $\le p$ 的段」，会自动跳过空段。

```python
import sys
from bisect import bisect_right

def main():
    data = sys.stdin.buffer.read().split()
    la, lb, k, q = map(int, data[:4])
    A = data[4].decode()
    B = data[5].decode()
    ban = {chr(97 + i): set() for i in range(26)}
    pos = 6
    for _ in range(k):
        ban[data[pos].decode()].add(data[pos + 1].decode())
        pos += 2
    # 对每个字母 x：B 中删掉所有被禁的字符，得到 x 之后依次拼接的那些 Bj
    F = {}
    for x in set(A):
        F[x] = B.translate({ord(c): None for c in ban[x]})
    # pre[i] = A[0..i-1] 一共贡献了多少个“二元组”
    pre = [0] * la
    s = 0
    for i, x in enumerate(A):
        pre[i] = s
        s += len(F[x])
    out = []
    for t in data[pos:pos + q]:
        t = int(t)
        p = t >> 1                     # 第 p 个二元组（每个二元组 2 个字符）
        i = bisect_right(pre, p) - 1   # 落在 A[i] 那一段
        x = A[i]
        out.append(x if t % 2 == 0 else F[x][p - pre[i]])
    print('\n'.join(out))

main()
```

## 2.6 01035：拼写检查（2021 · Medium）

<http://cs101.openjudge.cn/practice/01035/> · sol101 参考：<https://fuynaloft.github.io/sol101/oj/01035>

**题意**：词典最多 $10^4$ 个词，查询最多 50 个。查询词在词典里就输出 `x is correct`；否则按**词典顺序**输出所有与它「删一个、改一个、加一个字母」可达的词。

**思路**：查询只有 50 个，直接对每个查询扫一遍词典即可，$50\times10^4$ 次判断。关键是 `similar(a, b)` 要写对、写快：

- 等长：恰好一个位置不同；
- 长度差 1：让 $a$ 是长的那个，找到第一个不同的位置 $i$，判断 `a[i+1:] == b[i:]`；
- 长度差 $\ge2$：直接排除（先用长度过滤，能省掉大部分调用）。

**易错点**：输出顺序是**词典顺序**，不是字典序；没有相似词时输出 `x:`，冒号后面没有空格。

```python
import sys

def similar(a, b):
    """a、b 是否恰好差一次 删除/替换/插入"""
    la, lb = len(a), len(b)
    if la == lb:                       # 替换：恰好一个位置不同
        diff = 0
        for x, y in zip(a, b):
            if x != y:
                diff += 1
                if diff > 1:
                    return False
        return diff == 1
    if la < lb:
        a, b, la, lb = b, a, lb, la
    if la - lb != 1:
        return False
    i = 0                              # a 比 b 长 1：找到第一个不同位置，跳过 a 的这个字母
    while i < lb and a[i] == b[i]:
        i += 1
    return a[i + 1:] == b[i:]

def main():
    words = sys.stdin.read().split()
    k = words.index('#')
    dic, queries = words[:k], words[k + 1:]
    dset = set(dic)
    out = []
    for q in queries:
        if q == '#':
            break
        if q in dset:
            out.append(q + " is correct")
        else:
            lq = len(q)
            sim = [w for w in dic if abs(len(w) - lq) <= 1 and similar(q, w)]
            out.append(q + ":" + "".join(" " + w for w in sim))
    print('\n'.join(out))

main()
```

---

# 3. 排序与计数

## 3.1 05472：求逆序对数（2022 · Medium）

<http://cs101.openjudge.cn/practice/05472/>

**题意**：多组数据，求序列的逆序对数，$N\le20000$。

**思路**：归并排序。合并时若 `right[j] < left[i]`，则 `left[i:]` 都比 `right[j]` 大，一次贡献 `len(left) - i` 个逆序对。也可以用离散化 + 树状数组（见 3.3）。

**易错点**：相等元素不算逆序，合并时 `left[i] <= right[j]` 要先取左边。

```python
import sys

def sort_count(a):
    """归并排序，返回 (有序数组, 逆序对数)"""
    n = len(a)
    if n <= 1:
        return a, 0
    m = n // 2
    left, x = sort_count(a[:m])
    right, y = sort_count(a[m:])
    res, cnt, i, j = [], x + y, 0, 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            res.append(left[i]); i += 1
        else:
            res.append(right[j]); j += 1
            cnt += len(left) - i       # left[i:] 都比 right[j] 大
    res += left[i:]
    res += right[j:]
    return res, cnt

def main():
    data = sys.stdin.read().split()
    pos, out = 0, []
    while pos < len(data):
        n = int(data[pos]); pos += 1
        if n == 0:
            break
        a = list(map(int, data[pos:pos + n])); pos += n
        out.append(sort_count(a)[1])
    print('\n'.join(map(str, out)))

main()
```

## 3.2 31202：这也是逆序对?（2023、2025 两次 · Medium）

<http://cs101.openjudge.cn/practice/31202/>

**题意**：求满足 $i<j$ 且 $a_i+a_j>b_i+b_j$ 的对数，$n\le2\times10^5$。

**思路**：移项：$a_i+a_j>b_i+b_j \iff (a_i-b_i)+(a_j-b_j)>0$。令 $c_i=a_i-b_i$，问题变成「有多少对 $c_i+c_j>0$」，条件对 $i,j$ 对称，**与下标顺序无关**，可以排序。

排序后双指针：若 $c_l+c_r>0$，则 $c_l..c_{r-1}$ 与 $c_r$ 配对都满足，贡献 $r-l$，$r$ 左移；否则 $l$ 右移。也可以对每个 $j$ 二分 $c_i>-c_j$。

**讲解要点**：题名叫「逆序对」，是在诱导学生往归并排序上想。先把式子变形、看出条件对称，这一步是关键。

```python
import sys

def main():
    data = sys.stdin.buffer.read().split()
    n = int(data[0])
    c = sorted(int(data[1 + i]) - int(data[1 + n + i]) for i in range(n))
    # a[i]+a[j] > b[i]+b[j]  <=>  c[i]+c[j] > 0，其中 c = a - b；与下标顺序无关，可以排序
    ans, l, r = 0, 0, n - 1
    while l < r:
        if c[l] + c[r] > 0:
            ans += r - l               # c[l..r-1] 与 c[r] 配对都满足
            r -= 1
        else:
            l += 1
    print(ans)

main()
```

## 3.3 31808：宇宙文明冲突计数（2024 期末 C · Tough）

<http://cs101.openjudge.cn/practice/31808/>

**题意**：$n\le2\times10^5$ 个点，数「连线斜率绝对值 $\le1$」的点对，重合点算，竖直线不算。

**思路**：坐标旋转 45°，令 $u=x+y$，$v=x-y$，则
$$du\cdot dv=(dx+dy)(dx-dy)=dx^2-dy^2 .$$
所以 $|dy|\le|dx| \iff du\cdot dv\ge0$，即两点的 $u$、$v$ **同向变化**（允许相等）。边界情况也自动满足：重合点 $du=dv=0$ 计入；竖直线 $dx=0,dy\ne0$ 时 $du\cdot dv=-dy^2<0$，不计入。

于是按 $(u,v)$ 排序后，答案就是 $v$ 序列中满足 $i<j$ 且 $v_i\le v_j$ 的对数（非严格顺序对），用离散化 + 树状数组求。$u$ 相同的点按 $v$ 升序排，正好都被计入（$du=0$ 时乘积为 0，本来就合法）。

**性能**：Python 树状数组在 $2\times10^5$ 时约 1s，接近时限，考场上建议用 C++。

```python
import sys

def main():
    data = sys.stdin.buffer.read().split()
    n = int(data[0])
    pts = []
    for i in range(n):
        x, y = int(data[1 + 2 * i]), int(data[2 + 2 * i])
        pts.append((x + y, x - y))     # 旋转 45°：u = x+y, v = x-y
    # |dy| <= |dx|（且非竖直）  <=>  du * dv >= 0  <=>  u、v 同向不减
    pts.sort()
    vs = [v for _, v in pts]
    # 按 u（再按 v）排序后，答案 = 满足 i<j 且 v_i <= v_j 的对数（非严格顺序对）
    rank = {v: r + 1 for r, v in enumerate(sorted(set(vs)))}
    m = len(rank)
    tree = [0] * (m + 1)
    ans = 0
    for v in vs:
        r = rank[v]
        j = r
        while j:                       # 统计之前 <= v 的个数
            ans += tree[j]
            j -= j & -j
        while r <= m:
            tree[r] += 1
            r += r & -r
    print(ans)

main()
```

## 3.4 21509：序列的中位数（2020、2024 两次 · Medium）

<http://cs101.openjudge.cn/practice/21509/> · sol101 参考：<https://fuynaloft.github.io/sol101/oj-dsa/21509>

**题意**：输出前 1、3、5、… 个数的中位数。

**思路**：对顶堆。`low` 是大根堆，存较小的一半；`high` 是小根堆，存较大的一半。维持 `len(low) == len(high)` 或 `len(high) + 1`，奇数个元素时中位数就是 `low` 的堆顶。Python 的 `heapq` 只有小根堆，大根堆存负数。

```python
import sys, heapq

def main():
    data = sys.stdin.buffer.read().split()
    n = int(data[0])
    low, high = [], []                 # low：较小一半（大根堆，存负数）；high：较大一半（小根堆）
    out = []
    for i in range(n):
        x = int(data[1 + i])
        if not low or x <= -low[0]:
            heapq.heappush(low, -x)
        else:
            heapq.heappush(high, x)
        # 维持 len(low) == len(high) 或 len(high) + 1
        if len(low) > len(high) + 1:
            heapq.heappush(high, -heapq.heappop(low))
        elif len(high) > len(low):
            heapq.heappush(low, -heapq.heappop(high))
        if i % 2 == 0:
            out.append(-low[0])
    print('\n'.join(map(str, out)))

main()
```

## 3.5 31807：哈夫曼树 I（2025 期末 E · Tough）

<http://cs101.openjudge.cn/practice/31807/>

**题意**：集合中有 $b_i$ 个 $a_i$（$n,a_i,b_i\le2\times10^5$），求哈夫曼树的总权值（即 WPL，等于所有内部结点权值之和）。元素总数可达 $4\times10^{10}$，不能逐个入堆。

**思路**：把**同权值的结点压成一组** $(w,c)$，成批合并：

- 最小组 $(w,c)$ 有 $c\ge2$：最小的若干个数都是 $w$，哈夫曼会把它们两两配对。因为 $2w>w$，这 $\lfloor c/2\rfloor$ 次合并都发生在用到任何 $2w$ 之前，可以一次做完：产生 $(2w,\lfloor c/2\rfloor)$，代价 $\lfloor c/2\rfloor\cdot2w$；若 $c$ 是奇数，剩一个 $w$ 留在原地。
- 最小组只剩 1 个：和次小值 $w_2$ 合并一次，产生 $(w+w_2,1)$。

**进一步优化**：哈夫曼每次合并出的新权值**单调不减**，所以新结点放进一个普通队列就天然有序，不需要堆。原始权值排序后放一个队列，新结点放另一个队列，每次比较两个队首。这样把带堆的版本从 4.3s 降到 1.9s（本机）；jensen 实测最长 2.56s，时限 3s，仍然偏紧。

**易错点**：答案可达 $10^{17}$ 量级，C++ 要用 `long long`。

```python
import sys
from collections import deque

def main():
    data = sys.stdin.buffer.read().split()
    n = int(data[0])
    pairs = sorted((int(data[1 + 2 * i]), int(data[2 + 2 * i])) for i in range(n))
    # 两个队列：A 是原始权值（已排序），B 是合并产生的新结点。
    # 哈夫曼每次合并出的权值单调不减，所以 B 天然有序，不需要堆。
    # 每个元素是 [权值, 个数]：同权值的结点压成一组，成批处理。
    A = deque([w, c] for w, c in pairs)
    B = deque()
    total = sum(c for _, c in pairs)
    ans = 0

    def push(w, c):
        if B and B[-1][0] == w:
            B[-1][1] += c
        else:
            B.append([w, c])

    def front():                         # 返回当前最小的那一组（不弹出）
        if not B or (A and A[0][0] <= B[0][0]):
            return A
        return B

    while total > 1:
        Q = front()
        w, c = Q[0]
        if c >= 2:
            k = c // 2                   # 最小的 c 个两两配对，一次做 k 次合并
            ans += k * 2 * w
            total -= k
            if c & 1:
                Q[0][1] = 1              # 落单的一个留在队首
            else:
                Q.popleft()
            push(2 * w, k)
        else:                            # 只剩一个最小值：和次小值合并
            Q.popleft()
            Q2 = front()
            w2 = Q2[0][0]
            if Q2[0][1] == 1:
                Q2.popleft()
            else:
                Q2[0][1] -= 1
            ans += w + w2
            total -= 1
            push(w + w2, 1)
    print(ans)

main()
```

## 3.6 03702：距离排序（2020 · Easy）

<http://cs101.openjudge.cn/practice/03702/>

**题意**：三维空间中最多 10 个点，按距离从大到小输出所有点对。距离相同时，按点对在输入中出现的先后输出；每个点对里输入靠前的点写在前面。

**思路**：按 $(i,j)$、$i<j$ 的顺序生成点对，再按距离**稳定**排序。Python 的 `sort` 本身就是稳定的，相等元素保持原顺序，正好满足题目要求。题面提示里「冒泡满足、快排需要额外处理」说的就是稳定性。

**易错点**：比较时用**平方距离**（整数），不要用开方后的浮点数，否则相等的距离可能因为舍入误差被判成不等。

```python
import sys

def main():
    data = list(map(int, sys.stdin.read().split()))
    n = data[0]
    pts = [tuple(data[1 + 3 * i: 4 + 3 * i]) for i in range(n)]
    pairs = []
    for i in range(n):                 # 按 (i, j) 的输入顺序生成点对
        for j in range(i + 1, n):
            d2 = sum((a - b) ** 2 for a, b in zip(pts[i], pts[j]))
            pairs.append((d2, i, j))
    # sort 是稳定排序：距离相同的点对保持输入顺序。用平方距离（整数）比较，避免浮点误差
    pairs.sort(key=lambda p: -p[0])
    out = []
    for d2, i, j in pairs:
        out.append("(%d,%d,%d)-(%d,%d,%d)=%.2f" % (*pts[i], *pts[j], d2 ** 0.5))
    print('\n'.join(out))

main()
```

---

# 4. 栈与树

## 4.1 05444：堆栈基本操作（2023 · Easy）

<http://cs101.openjudge.cn/practice/05444/>

**题意**：$1..n$ 依次进栈，判断给定序列能否作为出栈序列，能则输出操作过程。

**思路**：对每个目标 $x$，把 $\le x$ 的还没进栈的元素都压进去，然后栈顶必须是 $x$，否则输出 `NO`。

**易错点**：提示说序列里可能有 $1..n$ 以外的数，要直接判 `NO`；中途失败时**之前记录的操作不能输出**，所以先存起来，最后统一输出。

```python
import sys

def main():
    data = sys.stdin.read().split()
    n = int(data[0])
    seq = list(map(int, data[1:]))
    stack, ops, nxt = [], [], 1        # nxt：下一个待进栈的元素
    ok = True
    for x in seq:
        if x < 1 or x > n:             # 提示：可能出现 1..n 之外的数
            ok = False
            break
        while nxt <= x:
            stack.append(nxt)
            ops.append("PUSH %d" % nxt)
            nxt += 1
        if stack and stack[-1] == x:
            stack.pop()
            ops.append("POP %d" % x)
        else:
            ok = False
            break
    print('\n'.join(ops) if ok else "NO")

main()
```

## 4.2 05414：由中根序列和后根序列重建二叉树（2024 · Easy）

<http://cs101.openjudge.cn/practice/05414/>

**思路**：后序的最后一个是根；在中序里找到根的位置 $m$，左边 $m-i_l$ 个是左子树，据此把后序也切成左、右两段，递归。前序是「根、左、右」，处理到根时直接输出即可，不必真的建树。

**易错点**：链状树深度可达 $n$，递归会爆栈。代码用显式栈，先压右子树再压左子树，保证左子树先处理。中序位置用字典预存，避免每次 `index()` 导致 $O(n^2)$。

```python
import sys

def main():
    lines = sys.stdin.read().split('\n')
    ino = lines[0].split()
    post = lines[1].split()
    idx = {v: i for i, v in enumerate(ino)}
    res = []
    # 显式栈代替递归：(中序区间 [il, ir], 后序区间 [pl, pr])
    stack = [(0, len(ino) - 1, 0, len(post) - 1)]
    while stack:
        il, ir, pl, pr = stack.pop()
        if il > ir:
            continue
        root = post[pr]                # 后序最后一个是根
        res.append(root)               # 前序：根先输出
        m = idx[root]
        left = m - il                  # 左子树结点数
        # 先压右子树、后压左子树，保证左子树先出栈
        stack.append((m + 1, ir, pl + left, pr - 1))
        stack.append((il, m - 1, pl, pl + left - 1))
    print(' '.join(res))

main()
```



```python
def build_preorder(inorder, postorder):
    if not inorder or not postorder:
        return []

    root = postorder[-1]  # 后序遍历的最后一个节点是根节点
    root_index = inorder.index(root)  # 在中序遍历中找到根节点

    # 递归构造左子树和右子树的前序遍历
    left_preorder = build_preorder(inorder[:root_index], postorder[:root_index])
    right_preorder = build_preorder(inorder[root_index + 1:], postorder[root_index:-1])

    return [root] + left_preorder + right_preorder 


inorder = list(map(int, input().split())) 
postorder = list(map(int, input().split()))  
preorder = build_preorder(inorder, postorder)
print(*preorder)
```



## 4.3 31812：平衡二叉树（2022 期末 5 · Tough）

<http://cs101.openjudge.cn/practice/31812/>

**题意**：结点的不平衡值 = 左右子树大小之差的绝对值。删除一个叶子，使剩余树的不平衡值之和最小。$n\le5\times10^4$。

> 思路
>
> 1. 先算出每个结点的子树大小 sz，以及原树的不平衡值之和 base。  
>
> 2. 删掉叶子 v 后，v 的每个祖先 u 都少了一个结点，而且少在 v 所在的那一侧。所以 u 的不平衡值只变化 ±1：     
>
>    - v 那一侧的子树严格更大：差值减 1，记 −1；     
>
>    - 两侧相等或 v 那一侧更小：差值加 1，记 +1。  
>
>3. 其他结点的不平衡值不变，被删的叶子本身贡献是 0。  
>
> 4. 从根往下累加每条路径上的 ±1，到达叶子时就得到删掉它的总变化量。答案是 base + 所有叶子中最小的变化量。
>
>  用 BFS 序代替递归，避免在 5 万层的链上爆栈。时间复杂度 O(n)。   
>
> ```python
> import sys
> def main():
>   d = sys.stdin.buffer.read().split()
>   n = int(d[0])
>   ch = [[] for _ in range(n + 1)]
>   for i in range(n - 1):
>       ch[int(d[1 + 2*i])].append(int(d[2 + 2*i]))
>   order = [1]                    # BFS 序，避免递归爆栈
>   for u in order:
>       order.extend(ch[u])
>   sz = [1] * (n + 1)
>   for u in reversed(order):
>       for c in ch[u]:
>           sz[u] += sz[c]
>   base = 0
>   delta = [0] * (n + 1)          # 根到该点路径上（不含自身）的变化量之和
>   best = None
>   for u in order:
>       c = ch[u]
>       if not c:                  # 叶子
>           if best is None or delta[u] < best:
>               best = delta[u]
>           continue
>       a = sz[c[0]]
>       b = sz[c[1]] if len(c) == 2 else 0
>       base += abs(a - b)
>       delta[c[0]] = delta[u] + (-1 if a > b else 1)
>       if len(c) == 2:
>           delta[c[1]] = delta[u] + (-1 if b > a else 1)
> 
>       print(delta)
>   print(base + best)
> main()
> ```
>
> 样例验证：原树的不平衡值是 3（结点 1）+ 3（结点 3）+ 0（结点 4）= 6。删掉叶子 5 时，沿路径的变化是：结点 4 两侧相等，+1；结点 3 这一侧更大，−1；结点 1  这一侧更大，−1。合计 −1，所以答案是 6 − 1 = 
>
> 5。
>

**思路**：删叶子 $v$ 只会影响 $v$ 的**祖先**：每个祖先 $u$ 在 $v$ 那一侧的子树大小减 1。设该侧大小为 $s$、另一侧为 $o$：

- $s>o$：$|s-1-o|=|s-o|-1$，不平衡值 **−1**；
- $s\le o$：$|s-1-o|=|s-o|+1$，不平衡值 **+1**（$s=o$ 时从 0 变成 1）。

叶子本身的不平衡值是 0，删掉没有影响。所以

$$\text{答案} = \text{原总和} + \min_{\text{叶子 } v}\sum_{u\text{ 是 } v \text{ 的祖先}}\delta_u ,$$

从根往下累加 $\delta$（类似前缀和），到叶子时取最小值，$O(n)$。

样例：原总和 6（结点 1、3 各 3），删叶子 5 时三个祖先的增量为 $+1,-1,-1$，答案 $6-1=5$。

**实现**：$n=5\times10^4$ 的链会让递归爆栈，用 BFS 序：正序传递增量，逆序累加子树大小。

```python
import sys

def main():
    data = sys.stdin.buffer.read().split()
    n = int(data[0])
    ch = [[] for _ in range(n + 1)]
    for i in range(n - 1):
        ch[int(data[1 + 2 * i])].append(int(data[2 + 2 * i]))
    # 先序得到 BFS 序，逆序累加子树大小（避免递归）
    order = [1]
    for u in order:
        order.extend(ch[u])
    size = [1] * (n + 1)
    for u in reversed(order):
        for v in ch[u]:
            size[u] += size[v]

    def side(u, k):                    # 第 k 个孩子的子树大小，不存在为 0
        return size[ch[u][k]] if k < len(ch[u]) else 0

    total = sum(abs(side(u, 0) - side(u, 1)) for u in range(1, n + 1))
    # gain[v]：删掉 v 子树里的某个叶子时，从根到 v 的父亲这些祖先的不平衡值变化量之和
    gain = [0] * (n + 1)
    best = None
    for u in order:
        L, R = side(u, 0), side(u, 1)
        for k, v in enumerate(ch[u]):
            mine, other = (L, R) if k == 0 else (R, L)
            # 本侧大小减 1：本侧更大则不平衡值 -1，否则 +1
            gain[v] = gain[u] + (-1 if mine > other else 1)
        if not ch[u]:                  # 叶子
            if best is None or gain[u] < best:
                best = gain[u]
    print(total + best)

main()
```

## 4.4 括号替换（2021 期末 A · Medium）

<http://cs101.openjudge.cn/practice/31844/> · 练习赛：<http://dsa.openjudge.cn/2026practicer/21A/>

**题意**：串中有 `<>{}[]()` 四种括号，每次操作可以把一个左括号换成另一种左括号，或者把一个右括号换成另一种右括号。问至少换几次才能变成合法括号序列，不可能则输出 `Impossible`。$|S|\le10^6$。

**思路**：替换不改变「左/右」属性，所以能否成功只取决于左右括号的结构是否合法。按普通括号匹配用栈扫一遍：

- 遇到右括号时栈空 → `Impossible`；
- 弹出的左括号与当前右括号种类不同 → 换其中一个即可，计数 +1；
- 扫完栈不空 → `Impossible`。

**为什么配对方式唯一**：只看左右属性时，合法序列的匹配关系是唯一确定的（每个右括号匹配最近的未匹配左括号），所以每一对种类不同的括号恰好需要一次替换，答案就是这些对的个数。

```python
import sys

def main():
    s = sys.stdin.readline().strip()
    match = {')': '(', ']': '[', '}': '{', '>': '<'}
    stack, cnt = [], 0
    for c in s:
        if c in match:
            if not stack:              # 右括号没有可配对的左括号，怎么换都没用
                print("Impossible")
                return
            if stack.pop() != match[c]:
                cnt += 1               # 种类不同：替换其中一个即可
        else:
            stack.append(c)
    print("Impossible" if stack else cnt)

main()
```

## 4.5 树上求和（2021 期末 C · Medium）

<http://cs101.openjudge.cn/practice/31846/> · 练习赛：<http://dsa.openjudge.cn/2026practicer/21C/>

**题意**：多组数据，每组给一个整数 $I$ 和一棵用 LISP S-表达式表示的二叉树（`()` 是空树，`(v L R)` 是非空树），问是否存在一条从根到**叶子**的路径，路径和为 $I$。表达式可能跨多行、含多余空格，单棵树最多 $5\times10^4$ 个结点。时限 1s，内存 **64MB**。

**基本思路**：模拟递归下降解析，用栈维护根到当前结点的路径和，遇到叶子时检查路径和是否等于 $I$。算法本身不难，难点是 **Python 在这题的时间、内存都很紧**。

**OpenJudge 提交过程（值得在课上讲）**：

| 版本 | 做法 | 结果 |
| :-- | :-- | :-- |
| 1 | `re.findall` 把整份输入切成 token 列表，再用栈解析 | **MLE**：token 列表太大 |
| 2 | 改成 `re.finditer` 逐个取 token | **TLE**：每个 token 都要生成 match 对象，太慢 |
| 3 | 预处理 + 分块 `findall` + 精简循环（下面的代码） | **AC**，合计 2030ms / 49968kB |

第 3 版的三个关键点：

1. **预处理只用 C 层单遍操作**：`translate` 删掉所有空白，再用 `replace(b'()', b' ')` 把空树换成一个空格。这样叶子 `(7 () ())` 变成 `(7  )`，**一个 token 就能认出叶子**，循环次数大约减半。空树换成空格而不是删掉，是为了避免 `5 () 22 (...` 删掉空树后，相邻两组的目标值粘成 `522`。（不要用 `re.sub`：它内部会先收集所有片段，实测峰值内存达 227MB。）
2. **分块 `findall`**：每次只切约 1MB。`)` 一定是 token 的结尾，在它后面切开不会切断 token。这样切词在 C 层完成、速度快，内存也有上界。
3. **不判断「一棵树在哪里结束」**：每组开头的目标值是不带括号的裸数字，看到下一个裸数字时，就结算上一组。

循环里只维护当前路径和 `cur` 和祖先值栈 `st`：`(v` 进入结点（`cur += v`），`)` 离开结点（`cur -= st.pop()`），`(v  )` 是叶子（检查 `cur + v`）。

**易错点**：整棵树是空树 `()` 时答案为 `no`，即使 $I=0$ 也一样（代码里这一组不会产生任何叶子，`found` 保持 False）；结点值可能为负，正则里要有 `-?`。

```python
import sys, re

def main():
    # 1) 删掉所有空白，再把空树 "()" 换成一个空格（都是 C 层的单遍操作，不产生中间列表）：
    #    叶子 "(7 () ())" 变成 "(7  )"。换成空格而不是删掉，是为了让 "5 ()  22 (..." 里
    #    相邻两组的目标值不会粘成一个数
    data = sys.stdin.buffer.read().translate(None, b' \t\r\n\v\f').replace(b'()', b' ')
    # 2) 切词：叶子 "(v  )"、非叶结点的开头 "(v"、结点结尾 ")"、每组开头的目标值 "v"
    tok_re = re.compile(rb'\(-?\d+ *\)|\(-?\d+|\)|-?\d+')
    res = []
    target = None
    found = False
    cur, st = 0, []                    # 当前根到结点的路径和；祖先的值
    pos, n, CH = 0, len(data), 1 << 20
    while pos < n:
        # 分块 findall（本题内存只有 64MB）。')' 一定是 token 的结尾，在它后面切不会切断 token
        end = n if pos + CH >= n else data.rfind(b')', pos, pos + CH) + 1
        if end <= pos:
            end = n
        for tok in tok_re.findall(data, pos, end):
            c = tok[0]
            if c == 41:                # ')'：离开一个非叶结点
                cur -= st.pop()
            elif c == 40:
                if tok[-1] == 41:      # "(v)"：叶子
                    if cur + int(tok[1:-1]) == target:
                        found = True
                else:                  # "(v"：进入一个非叶结点
                    v = int(tok[1:])
                    cur += v
                    st.append(v)
            else:                      # 裸数字：新一组的目标值，先结算上一组
                if target is not None:
                    res.append("yes" if found else "no")
                target = int(tok)
                found, cur, st = False, 0, []
        pos = end
    if target is not None:
        res.append("yes" if found else "no")
    print('\n'.join(res))

main()
```

---

# 5. 图

## 5.1 30363：动态图连通性（2025 · Medium）

<http://cs101.openjudge.cn/practice/30363/>

**题意**：不断加边，每次加边后输出连通点对数。

**思路**：答案 $=\sum_{\text{连通块}}\binom{k}{2}$。合并大小为 $s_a$、$s_b$ 的两块时，新增点对正好是 $s_a\cdot s_b$，增量维护即可。并查集要路径压缩 + 按大小合并；重边和自环（同一块）不改变答案。

```python
import sys

def main():
    data = sys.stdin.buffer.read().split()
    n, q = int(data[0]), int(data[1])
    parent = list(range(n + 1))
    size = [1] * (n + 1)

    def find(x):
        root = x
        while parent[root] != root:
            root = parent[root]
        while parent[x] != root:       # 路径压缩
            parent[x], x = root, parent[x]
        return root

    ans, out = 0, []
    for i in range(q):
        a = find(int(data[2 + 2 * i]))
        b = find(int(data[3 + 2 * i]))
        if a != b:
            ans += size[a] * size[b]   # 两块合并，新增 |A|·|B| 个连通点对
            if size[a] < size[b]:
                a, b = b, a
            parent[b] = a              # 按大小合并
            size[a] += size[b]
        out.append(ans)
    print('\n'.join(map(str, out)))

main()
```

## 5.2 05443：兔子与樱花（2023 · Medium）

<http://cs101.openjudge.cn/practice/05443/> · sol101 参考：<https://fuynaloft.github.io/sol101/oj-dsa/05443>

**思路**：$P<30$，直接 Floyd。维护 `nxt[i][j]`（从 $i$ 到 $j$ 的第一步），松弛时更新为 `nxt[i][k]`，还原路径时从起点一步步走。输出格式 `A->(d)->B->(d)->C`，起点等于终点时只输出地名。

**易错点**：可能有重边，读边时取较小值。

```python
import sys

def main():
    data = sys.stdin.read().split()
    pos = 0
    p = int(data[pos]); pos += 1
    names = data[pos:pos + p]; pos += p
    id_ = {s: i for i, s in enumerate(names)}
    INF = float('inf')
    dist = [[INF] * p for _ in range(p)]
    nxt = [[-1] * p for _ in range(p)]   # nxt[i][j]：从 i 走向 j 的第一步
    for i in range(p):
        dist[i][i] = 0
        nxt[i][i] = i
    q = int(data[pos]); pos += 1
    for _ in range(q):
        a, b, w = id_[data[pos]], id_[data[pos + 1]], int(data[pos + 2]); pos += 3
        if w < dist[a][b]:               # 可能有重边，取较短的
            dist[a][b] = dist[b][a] = w
            nxt[a][b], nxt[b][a] = b, a
    for k in range(p):                   # Floyd
        dk = dist[k]
        for i in range(p):
            di, dik = dist[i], dist[i][k]
            if dik == INF:
                continue
            for j in range(p):
                if dik + dk[j] < di[j]:
                    di[j] = dik + dk[j]
                    nxt[i][j] = nxt[i][k]
    r = int(data[pos]); pos += 1
    out = []
    for _ in range(r):
        u, v = id_[data[pos]], id_[data[pos + 1]]; pos += 2
        path = [names[u]]
        while u != v:
            w = nxt[u][v]
            path.append("->(%d)->%s" % (dist[u][w], names[w]))
            u = w
        out.append(''.join(path))
    print('\n'.join(out))

main()
```

## 5.3 27351：01最小生成树（2023 · Tough）

<http://cs101.openjudge.cn/practice/27351/> · sol101 参考：<https://fuynaloft.github.io/sol101/oj-dsa/27351>

**题意**：$n\le10^5$ 个点的完全图，其中 $m\le2\times10^5$ 条边权为 1，其余权为 0，求 MST 权值和。

**思路**：按 Kruskal 的思路，先用所有 0 边把图连成若干块，再用 1 边把这些块连起来（完全图一定能连上）。所以答案 $=$「0 边图的连通块数」$-1$。

0 边图是 1 边图的**补图**，边数是 $O(n^2)$，不能显式建。经典做法是在补图上 BFS，并维护「还没访问的点集」：处理点 $u$ 时，扫一遍未访问集合，不和 $u$ 有 1 边的点都是补图邻居，直接加入队列。每次扫描中，被访问的点只会被处理一次；留下来的点一定和 $u$ 有 1 边，可以算到那条边头上。总复杂度 $O(n+m)$。

**Python 坑（实测）**：如果用 `unvisited.discard(v)` 逐个删除，大数据跑了 12.9s。原因是 Python 的 `set` 删除元素后**不会缩小哈希表**，之后每次遍历仍按原表大小扫描。改成每轮重建一个新集合 `{v for v in unvisited if v in one[u]}` 后降到 0.2s。

```python
import sys

def main():
    data = sys.stdin.buffer.read().split()
    n, m = int(data[0]), int(data[1])
    one = [set() for _ in range(n + 1)]   # 权为 1 的边
    for i in range(m):
        a, b = int(data[2 + 2 * i]), int(data[3 + 2 * i])
        one[a].add(b)
        one[b].add(a)
    # 答案 = “0 边图”（补图）的连通块数 - 1
    unvisited = set(range(1, n + 1))
    comps = 0
    while unvisited:
        comps += 1
        queue = [unvisited.pop()]
        for u in queue:
            ou = one[u]
            # 补图里 u 的未访问邻居 = unvisited 中不在 one[u] 里的点
            nb = [v for v in unvisited if v not in ou]
            if nb:
                # 用新集合替换：留下来的点一定在 one[u] 里，个数 <= deg(u)
                # （不要逐个 discard：Python 的 set 删元素后不缩容，遍历仍按原表大小算）
                unvisited = {v for v in unvisited if v in ou}
                queue.extend(nb)
    print(comps - 1)

main()
```

## 5.4 31811：最小完全图（2022 期末 3 · Tough）

<http://cs101.openjudge.cn/practice/31811/>

**题意**：给一棵带权树 $T$，补全成完全图 $G$（边权为整数），使 $T$ 是 $G$ 的**唯一** MST，并使总边权最小。

**思路**：MST 唯一的充要条件是：每条非树边 $(x,y)$ 的权值**严格大于**树上 $x$ 到 $y$ 路径的最大边权。所以每条非树边取「路径最大边 + 1」。

直接对 $O(n^2)$ 个点对求路径最大值太慢。换个角度，**按边权从小到大**模拟 Kruskal 合并：合并大小为 $s_a$、$s_b$ 的两块的那条边权为 $d$，此时两块之间所有点对的路径最大值都恰好是 $d$（更早处理的边都 $\le d$）。两块之间共 $s_a s_b$ 个点对，其中 1 条是树边本身，其余 $s_as_b-1$ 条非树边各取 $d+1$：

$$\textit{ans} \mathrel{+}= d + (s_as_b-1)(d+1).$$

样例：$1+(1\cdot1-1)\cdot2=1$，$1+(2\cdot1-1)\cdot2=3$，$2+(3\cdot1-1)\cdot3=8$，合计 12。

**易错点**：答案会超过 32 位整数，C++ 用 `long long`。

```python
import sys

def main():
    data = sys.stdin.buffer.read().split()
    n = int(data[0])
    edges = sorted((int(data[3 + 3 * i]), int(data[1 + 3 * i]), int(data[2 + 3 * i]))
                   for i in range(n - 1))
    parent = list(range(n + 1))
    size = [1] * (n + 1)

    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x

    ans = 0
    for d, u, v in edges:              # 按 Kruskal 的顺序合并
        a, b = find(u), find(v)
        # 两块之间共 sa*sb 条边：一条是树边 d，其余必须 > d，取 d+1
        ans += d + (size[a] * size[b] - 1) * (d + 1)
        if size[a] < size[b]:
            a, b = b, a
        parent[b] = a
        size[a] += size[b]
    print(ans)

main()
```

## 5.5 05442：兔子与星空（2020 · Medium）

<http://cs101.openjudge.cn/practice/05442/> · sol101 参考：<https://fuynaloft.github.io/sol101/oj-dsa/05442>

**思路**：标准最小生成树，$n\le26$、边数 $\le75$，Kruskal 或 Prim 都可以。难点只在读入格式：每行是「字母 $k$ 然后 $k$ 对（字母，权值）」，全部按空白切开后顺序读取即可。

```python
import sys

def main():
    data = sys.stdin.read().split()
    n = int(data[0]); pos = 1
    edges = []
    for _ in range(n - 1):
        u = ord(data[pos]) - 65; k = int(data[pos + 1]); pos += 2
        for _ in range(k):
            edges.append((int(data[pos + 1]), u, ord(data[pos]) - 65))
            pos += 2
    edges.sort()                       # Kruskal
    parent = list(range(n))

    def find(x):
        while parent[x] != x:
            parent[x] = parent[parent[x]]
            x = parent[x]
        return x

    ans = 0
    for w, u, v in edges:
        a, b = find(u), find(v)
        if a != b:
            parent[a] = b
            ans += w
    print(ans)

main()
```

## 5.6 21515：电话线路（2020 · Tough）

<http://cs101.openjudge.cn/practice/21515/> · sol101 参考：<https://fuynaloft.github.io/sol101/oj-dsa/21515>

**题意**：从 1 到 $N$ 选一条路径，路径上最多 $K$ 条边免费，费用为剩下的边里最贵的那条（没有剩下的边则为 0）。求最小费用，1 与 $N$ 不连通时输出 $-1$。$N\le1000$，$P\le2000$。

**思路**：**二分答案 + 0-1 BFS**。

- 判定「费用 $\le x$ 能否做到」：路径上所有价格 $>x$ 的边都必须用免费名额。把价格 $>x$ 的边权设为 1、其余设为 0，求 1 到 $N$ 的最短路，看是否 $\le K$。
- 判定结果关于 $x$ 单调：$x$ 越大，需要免费的边越少。
- 答案一定是 0 或某条边的价格，所以在这些候选值上二分。边权只有 0/1，最短路用双端队列（0 边插队首，1 边插队尾），单次 $O(N+P)$。

总复杂度 $O((N+P)\log P)$。先用最大的候选值判一次：如果这都不行，说明 1 与 $N$ 不连通，输出 $-1$。

```python
import sys
from collections import deque

def main():
    data = sys.stdin.buffer.read().split()
    n, p, k = int(data[0]), int(data[1]), int(data[2])
    adj = [[] for _ in range(n + 1)]
    ws = {0}
    for i in range(p):
        a, b, l = int(data[3 + 3 * i]), int(data[4 + 3 * i]), int(data[5 + 3 * i])
        adj[a].append((b, l))
        adj[b].append((a, l))
        ws.add(l)

    def ok(x):
        """只付 x：路径上 > x 的边必须免费，问最少要免费几条（0-1 BFS）是否 <= k"""
        INF = n + 1
        dist = [INF] * (n + 1)
        dist[1] = 0
        dq = deque([1])
        while dq:
            u = dq.popleft()
            du = dist[u]
            for v, l in adj[u]:
                c = du + (1 if l > x else 0)
                if c < dist[v]:
                    dist[v] = c
                    if l > x:
                        dq.append(v)
                    else:
                        dq.appendleft(v)
        return dist[n] <= k

    cand = sorted(ws)                  # 答案一定是 0 或某条边的价格
    if not ok(cand[-1]):               # 全部免费都到不了 → 不连通
        print(-1)
        return
    lo, hi = 0, len(cand) - 1          # 二分：ok(x) 关于 x 单调
    while lo < hi:
        mid = (lo + hi) // 2
        if ok(cand[mid]):
            hi = mid
        else:
            lo = mid + 1
    print(cand[lo])

main()
```

## 5.7 01182：食物链（2021 · Tough）

<http://cs101.openjudge.cn/practice/01182/> · sol101 参考：<https://fuynaloft.github.io/sol101/oj-dsa/01182>

**思路**：**带权并查集**。$d[x]$ 记录 $x$ 与父结点的类别差（模 3）：0 表示同类，1 表示 $x$ 吃父结点，2 表示父结点吃 $x$。路径压缩后，$d[x]$ 就是 $x$ 相对根的类别差。

- 「$X$ 与 $Y$ 同类」要求 $d[X]-d[Y]\equiv0$；「$X$ 吃 $Y$」要求 $d[X]-d[Y]\equiv1\pmod 3$。
- 两者已在同一集合：直接检查上面的式子，不满足就是假话。
- 不在同一集合：合并 $r_X\to r_Y$，令 $d[r_X]=d[Y]-d[X]+\textit{rel}$，使式子成立。

另一种常见写法是「拆点 / 扩展域」：每个动物开 3 个点（同类、猎物、天敌），用普通并查集维护。课上可以两种都讲。

**易错点**：$X$ 或 $Y$ 大于 $N$、$X$ 吃 $X$，都直接算假话，**不参与合并**；路径压缩时 $d$ 要从靠近根的一端往回累加。

```python
import sys

def main():
    data = sys.stdin.buffer.read().split()
    n, k = int(data[0]), int(data[1])
    parent = list(range(n + 1))
    d = [0] * (n + 1)                  # d[x] = (x 的类别 - 父结点类别) mod 3；x 吃 y 记作差为 1

    def find(x):
        path = []
        while parent[x] != x:
            path.append(x)
            x = parent[x]
        root = x
        # 路径压缩：从靠近根的一端往回累加，把每个点的 d 改成相对根的值
        for y in reversed(path):
            if parent[y] != root:
                d[y] = (d[y] + d[parent[y]]) % 3
                parent[y] = root
        return root

    false = 0
    for i in range(k):
        t, x, y = int(data[2 + 3 * i]), int(data[3 + 3 * i]), int(data[4 + 3 * i])
        if x > n or y > n or (t == 2 and x == y):
            false += 1
            continue
        rel = t - 1                    # 同类 0，x 吃 y 为 1
        rx, ry = find(x), find(y)
        if rx == ry:
            if (d[x] - d[y]) % 3 != rel:
                false += 1
        else:
            parent[rx] = ry            # 使 d[x] + d[rx] - d[y] ≡ rel
            d[rx] = (d[y] - d[x] + rel) % 3
    print(false)

main()
```



《挑战程序设计竞赛（第2版）》的2.4.4并查集，也有讲到。

```python
# 并查集，https://zhuanlan.zhihu.com/p/93647900/
'''
我们设[0,n)区间表示同类，[n,2*n)区间表示x吃的动物，[2*n,3*n)表示吃x的动物。

如果是关系1：
　　将y和x合并。将y吃的与x吃的合并。将吃y的和吃x的合并。
如果是关系2：
　　将y和x吃的合并。将吃y的与x合并。将y吃的与吃x的合并。
原文链接：https://blog.csdn.net/qq_34594236/article/details/72587829
'''
# p = [0]*150001

def find(x):	# 并查集查询
    if p[x] == x:
        return x
    else:
        p[x] = find(p[x])	# 父节点设为根节点。目的是路径压缩。
        return p[x]

n,k = map(int, input().split())

p = [0]*(3*n + 1)
for i in range(3*n+1):	#并查集初始化
    p[i] = i

ans = 0
for _ in range(k):
    a,x,y = map(int, input().split())
    if x>n or y>n:
        ans += 1; continue
    
    if a==1:
        if find(x+n)==find(y) or find(y+n)==find(x):
            ans += 1; continue
        
        # 合并
        p[find(x)] = find(y)				
        p[find(x+n)] = find(y+n)
        p[find(x+2*n)] = find(y+2*n)
    else:
        if find(x)==find(y) or find(y+n)==find(x):
            ans += 1; continue
        p[find(x+n)] = find(y)
        p[find(y+2*n)] = find(x)
        p[find(x+2*n)] = find(y+n)

print(ans)
```



## 5.8 魔塔（2021 期末 E · Tough）

<http://cs101.openjudge.cn/practice/31847/> · 练习赛：<http://dsa.openjudge.cn/2026practicer/21E/>

**题意**：$n\le200$ 个点、$m\le5\times10^4$ 条边的无向连通图（可能有重边）。每条边有守卫，防御力 $v$、攻击力 $w$；要通过这条边，需要自己的攻击力 $a\ge v$ 且防御力 $b\ge w$。每点攻击力花 $A$，每点防御力花 $B$。求走遍所有点的最小花费 $Aa+Bb$。

**思路**：选定 $(a,b)$ 后，可用的边是 $v\le a$ 且 $w\le b$ 的那些，要求它们把图连通。

- **枚举 $a$**：把边按 $v$ 排序，依次「解锁」。$a$ 只需取某条边的 $v$。
- 对每个前缀，最小的 $b$ 就是这些边关于 $w$ 的**最小瓶颈生成树**的最大边。最小生成树一定是最小瓶颈生成树，所以只要**动态维护关于 $w$ 的最小生成森林**。
- 加入新边 $(x,y,w)$：
  - $x,y$ 不连通：直接加入；
  - 已连通：找树上 $x$–$y$ 路径上 $w$ 最大的边，若新边更小就替换它（环性质）。
- 树连通后，用 $A\cdot v+B\cdot\max w$ 更新答案。

每次加边是 $O(n)$，总复杂度 $O(m\log m+mn)$。

**Python 实现要点（实测）**：

- 第一版每次用 BFS 找树上路径，最坏数据（$v$ 递增、$w$ 递减，每条边都触发替换）本机要 2.4s。
- 改成「有根树 + 父指针」：两端往上爬求 LCA 得到路径最大边，替换时把被切下的子树**换根**（reroot，反转一段父指针）后挂到另一端。这样降到 0.2s。
- 剪枝：树已连通且新边 $w\ge$ 树上最大 $w$ 时，不可能替换任何边，直接跳过。

```python
import sys

def main():
    data = sys.stdin.buffer.read().split()
    n, m = int(data[0]), int(data[1])
    A, B = int(data[2]), int(data[3])
    edges = []
    for i in range(m):
        x, y, v, w = (int(t) for t in data[4 + 4 * i: 8 + 4 * i])
        if x != y:                     # 自环没用
            edges.append((v, w, x, y))
    edges.sort()                       # 按防御力 v 从小到大，逐条“解锁”

    # 当前（关于 w 的）最小生成森林，用有根树存：par[u] 是父结点，pw[u] 是 u-par[u] 这条边的 w
    par = [0] * (n + 1)
    pw = [0] * (n + 1)
    mark = [0] * (n + 1)               # 求 LCA 时给祖先打时间戳
    stamp = 0

    def reroot(u):
        """把 u 变成它所在树的根：沿 u 到根的路径把父指针反过来"""
        prev, prevw, cur = 0, 0, u
        while cur:
            nxt, w0 = par[cur], pw[cur]
            par[cur], pw[cur] = prev, prevw
            prev, prevw, cur = cur, w0, nxt

    tree_edges, best, cur_max = 0, -1, 0
    for v, w, x, y in edges:
        if tree_edges == n - 1 and w >= cur_max:
            continue                   # 不可能替换掉任何树边
        stamp += 1
        u = x
        while u:                       # 标记 x 的所有祖先
            mark[u] = stamp
            u = par[u]
        u = y
        while u and mark[u] != stamp:  # y 往上爬，直到碰到 x 的祖先（LCA）或到根
            u = par[u]
        if not u:                      # 不在同一棵树：直接连上
            reroot(x)
            par[x], pw[x] = y, w
            tree_edges += 1
            if w > cur_max:
                cur_max = w
        else:                          # 成环：找环上 w 最大的边 (c, par[c])
            lca = u
            mw, c, side = -1, 0, 0
            u = x
            while u != lca:
                if pw[u] > mw:
                    mw, c, side = pw[u], u, 0
                u = par[u]
            u = y
            while u != lca:
                if pw[u] > mw:
                    mw, c, side = pw[u], u, 1
                u = par[u]
            if w >= mw:
                continue
            par[c] = 0                 # 删掉 c-par[c]，c 成为被切下那棵子树的根
            if side == 0:              # c 在 x 一侧：x 换根后挂到 y 下面
                reroot(x)
                par[x], pw[x] = y, w
            else:
                reroot(y)
                par[y], pw[y] = x, w
            cur_max = max(pw)
        if tree_edges == n - 1:        # 已经连通：攻击力取 v，防御力取树上最大 w
            cost = A * v + B * cur_max
            if best < 0 or cost < best:
                best = cost
    print(best)

main()
```

---

# 6. 哈希

## 6.1 02804：词典（2022 · Easy）

<http://cs101.openjudge.cn/practice/02804/> · sol101 参考：<https://fuynaloft.github.io/sol101/oj/02804>

**思路**：外语单词 → 英文单词建 `dict`，查不到输出 `eh`。唯一要注意的是读入：词典与文档之间隔一个空行，按行读入找空行即可。

```python
import sys

def main():
    lines = sys.stdin.read().split('\n')
    d, i = {}, 0
    while i < len(lines) and lines[i].strip():
        en, fo = lines[i].split()
        d[fo] = en
        i += 1
    out = [d.get(w.strip(), "eh") for w in lines[i + 1:] if w.strip()]
    print('\n'.join(out))

main()
```

## 6.2 31809：回文子序列（2023 期末 2 · Medium）

<http://cs101.openjudge.cn/practice/31809/>

**题意**：判断序列是否有长度 $\ge3$ 的回文**子序列**。

**思路**：长度 $\ge3$ 的回文子序列存在 $\iff$ 存在长度恰为 3 的回文子序列 $a_i\,a_k\,a_j$ $\iff$ 存在 $i<j$，$a_i=a_j$ 且 $j-i\ge2$。必要性：取任一长度 $\ge3$ 的回文子序列，它的首、尾、中间任一个元素就构成长度 3 的回文。

所以只需记录每个值**第一次**出现的位置，扫描时看当前位置与它的距离是否 $\ge2$。

**易错点**：`1 1 2` 是 NO（两个 1 相邻，中间没有元素）；`1 2 2 1` 是 YES（`1 2 1`）。

```python
import sys

def main():
    data = sys.stdin.buffer.read().split()
    t = int(data[0]); pos = 1
    out = []
    for _ in range(t):
        n = int(data[pos]); pos += 1
        first = {}
        ans = "NO"
        for j in range(n):
            x = data[pos + j]
            if x in first:
                if j - first[x] >= 2:  # 两端相同、中间至少隔一个 → 长度 3 的回文
                    ans = "YES"
                    break
            else:
                first[x] = j
        pos += n
        out.append(ans)
    print('\n'.join(out))

main()
```

## 6.3 数字去重（2020 期末 A · Easy）

<http://cs101.openjudge.cn/practice/31845/> · 练习赛：<http://dsa.openjudge.cn/2026practicer/20A/>

**题意**：多组数据，每组 $n\le10^6$ 个数，去掉重复的，只保留第一次出现的，按原顺序输出。内存 **128MB**。

**思路**：哈希集合记录见过的数，顺序扫描，没见过的输出。算法是送分的，但 **Python 的内存会卡住**。

**OpenJudge 提交过程**：

- 第一版 `' '.join(dict.fromkeys(data[pos:pos+n]))` 写起来最短，但被判 **MLE**。$10^6$ 个互不相同的数时，`split()` 出的 token 列表、`dict`、最后 `join` 时一次性生成的百万个字符串同时存在，实测峰值约 200MB。
- 第二版（下面的代码）**AC**，合计 971ms / 85956kB。改动有三处：
  - `re.finditer` 逐个取数，不建 token 列表；
  - 用 `int` 的集合去重；
  - 每攒 4096 个结果就写出一次，不在最后一次性 `join`。

**易错点**：分批写出时，空格要写在**每批前面**（第一批除外）。如果写在每批后面，去重后个数恰好是 4096 的倍数时行末会多一个空格。

C++ 用 `unordered_set` + 逐个输出即可，没有这些顾虑。

```python
import sys, re

def main():
    data = sys.stdin.buffer.read()
    it = re.finditer(rb'-?\d+', data)  # 逐个取数，不把 10^6 个 token 一次切成列表
    write = sys.stdout.write
    t = int(next(it).group())
    for _ in range(t):
        n = int(next(it).group())
        seen = set()
        buf = []
        sep = ''                       # 第一批前面不加空格，行末也不会多空格
        for _ in range(n):
            x = int(next(it).group())
            if x not in seen:
                seen.add(x)
                buf.append(x)
                if len(buf) == 4096:   # 攒一小批就写出去，避免最后一次 join 百万个字符串
                    write(sep + ' '.join(map(str, buf)))
                    sep = ' '
                    buf.clear()
        if buf:
            write(sep + ' '.join(map(str, buf)))
        write('\n')
        del seen

main()
```

---

## 附：验证方式

| 层次 | 内容 |
| :-- | :-- |
| 样例 | 28 道题的题面样例全部通过 |
| 对拍 | 31202、31806、31807、31808、1000007、27351、31810、31811、31812、31809、05444、05472、21509、02406、21515、括号替换、01035、树上求和、01182、魔塔、数字去重、03702 与暴力解法随机对拍（各 150–300 组） |
| jensen 数据 | `~/git/cs101.openjudge.cn/data/openjudge/tests/` 下的数据：24 道题 747 个测试点全部通过 |
| 自造大数据 | 数字去重、括号替换、树上求和、魔塔没有现成数据，在 jensen 上用自造最大规模数据（含最坏情况）测时间与内存 |
| OpenJudge | 练习赛 2026practicer 全部 30 个题位 Python3 提交 AC（见 1.5 节） |
