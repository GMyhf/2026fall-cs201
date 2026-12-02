# 章节练习题习题课讲义（2026 Fall 第 2–12 章）

*Updated 2026-12-02 17:10 GMT+8*  
*Compiled by Hongfei Yan (2026 Fall)*  
*题目清单：[DSA_chapter_practice_questions.md](DSA_chapter_practice_questions.md)；历年期末讲义：[DSA_previous_exam_solutions.md](DSA_previous_exam_solutions.md)*

> 传闻今年期末机考会从下面 8 个章节练习里出 2 道原题。本讲义覆盖这 8 个练习的全部 **25 道题**，给出思路、易错点和**完整可提交的 Python 代码**。
>
> **这个传闻有历史依据**：25 题里已经有 **8 道**在 2020–2025 期末考过原题——05444（2023）、02406（2025）、05414（2024）、05442（2020）、05443（2023）、05472（2022）、03702（2020）、01035（2021）。这 8 题在历年讲义里已有详细讲解，本讲义只做简要回顾并附上代码。
>
> **代码都已验证**：① 25 题的题面样例全部通过；② 23 题（外加 06308 的单组版 04081）用 jensen 上 `cs101.openjudge.cn` 题库的测试数据跑过，**957 个测试点全部通过**；③ cs101 题库里没有的 2 题（03866 滑动窗口、06308 树的转换多组版）已新建并发布为 cs101 practice/[31848](http://cs101.openjudge.cn/practice/31848/)、[31849](http://cs101.openjudge.cn/practice/31849/)（jensen 私有题 1000016、1000017），各 21 组自产数据，讲义代码 21/21 通过，在 jensen 与 OpenJudge 平台上都 Accepted（见 §1.3 与文末附录）。下文「实测」指本机 Python 3 单个测试点的最长耗时。

## 1. 总览

### 1.1 题目一览

| # | 练习 | 题目 | 难度 | 核心算法 | 复杂度 | 实测 / 时限 | 往年期末 |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| §2 第 2 章 线性表 | | | | | | | |
| 2.1 | ch2 A | 02934 字符串插入 | Easy | 字符串切片 | $O(L)$ | 0.01s / 1s | |
| 2.2 | ch2 B | 05467 多项式加法 | Easy | 按幂合并（dict） | $O(L\log L)$ | 0.01s / 1s | |
| 2.3 | ch2 C | 07207 神奇的幻方 | Medium | 模拟（Siamese 法） | $O(N^2)$ | 0.01s / 1s | |
| §3 第 3 章 栈与队列 | | | | | | | |
| 3.1 | ch3 A | 03866 滑动窗口 | Medium | 单调队列 | $O(n)$ | 0.97s* / 12s | |
| 3.2 | ch3 B | 05444 堆栈基本操作 | Easy | 栈模拟 | $O(n)$ | 0.02s / 1s | 2023 |
| 3.3 | ch3 C | 03882 中缀表达式的值 | Medium | 双栈求值 | $O(L)$ | 0.03s / 0.2s | |
| §4 第 4 章 字符串 | | | | | | | |
| 4.1 | ch4 A | 01936 全在其中 | Easy | 双指针判子序列 | $O(\lvert s\rvert+\lvert t\rvert)$ | 0.02s / 1s | |
| 4.2 | ch4 B | 02406 字符串乘方 | Medium | KMP 求最小周期 | $O(n)$ | 0.17s / 3s(总) | 2025 |
| 4.3 | ch4 C | 05349 合格的字符串 | Easy | 模板逐位匹配 | $O(nL)$ | 0.01s / 1s | |
| §5 第 5 章 二叉树 | | | | | | | |
| 5.1 | ch5 A | 05414 中根+后根重建二叉树 | Easy | 分治 | $O(n)$ | 0.01s / 0.5s | 2024 |
| 5.2 | ch5 B | 05430 表达式·表达式树·表达式求值 | Tough | 建表达式树 + 画树 | $O(L+2^h)$ | 0.01s / 1s | |
| 5.3 | ch5 C | 03720 文本二叉树 | Medium | 栈确定父子 + 三种遍历 | $O(n)$ | 0.01s / 1s | |
| §6 第 6 章 树 | | | | | | | |
| 6.1 | ch6 A | 06308 树的转换（多组） | Medium | 一遍扫描求两种高度 | $O(L)$ | 0.32s* / 5s | |
| 6.2 | ch6 B | 01703 发现它，抓住它 | Medium | 并查集（2N 扩展域） | $O(M\,\alpha(N))$ | 0.08s / 1s | |
| 6.3 | ch6 C | 02524 宗教信仰 | Medium | 并查集数连通块 | $O(m\,\alpha(n))$ | 0.06s / 5s | |
| §7 第 7 章 图 | | | | | | | |
| 7.1 | ch7 A | 05442 兔子与星空 | Medium | Kruskal | $O(E\log E)$ | 0.01s / 1s | 2020 |
| 7.2 | ch7 B | 05443 兔子与樱花 | Medium | Floyd + 路径还原 | $O(P^3)$ | 0.01s / 1s | 2023 |
| 7.3 | ch7 C | 04084 拓扑排序 | Easy | Kahn + 小根堆 | $O((v+a)\log v)$ | 0.01s / 10s | |
| §8 第 8 章 排序 | | | | | | | |
| 8.1 | ch8 A | 05472 求逆序对数 | Medium | 归并排序 | $O(n\log n)$ | 0.05s / 0.5s(总) | 2022 |
| 8.2 | ch8 B | 03702 距离排序 | Easy | 稳定排序 | $O(n^2\log n)$ | 0.01s / 1s | 2020 |
| 8.3 | ch8 C | 01002 方便记忆的电话号码 | Easy | 字母映射 + 计数 + 排序 | $O(n\log n)$ | 0.57s / 2s | |
| §9 第 10–12 章 检索、索引与综合 | | | | | | | |
| 9.1 | ch10–12 A | 01035 拼写检查 | Medium | 编辑距离为 1 的判定 | $O(q\cdot\lvert D\rvert\cdot L)$ | 0.11s / 2s | 2021 |
| 9.2 | ch10–12 B | 31193 倒排文档 | Easy | 倒排表 + 词频排序 | $O(W\log W)$ | 0.05s / 1s | |
| 9.3 | ch10–12 C | 01830 开关问题 | Tough | GF(2) 高斯消元 | $O(N^3)$ | 0.01s / 1s | |
| 9.4 | ch10–12 D | 01610 四分树 | Medium | 二维前缀和 + BFS | $O(N^2)$ | 0.06s / 1s | |

\* 03866、06308 用的是 31848、31849（jensen 私有题 1000016、1000017）的自产数据；03866 的耗时取本机 $n=10^6$、$k=1000$ 随机数据（比私有题数据里最慢的一组更慢）。

**难度标注**：Easy / Medium / Tough。05467、07207、05414、05430、03720、04081、01703、02524、05442、05443、01035、02406 与课程每日选作题单一致，其余按考场上的思维难度与实现量评定。25 题中 Easy 10 道、Medium 13 道、Tough 2 道（05430 画树、01830 高斯消元）。

### 1.2 复习建议

- **8 道往年考过的题**（表中最后一列有年份）优先保证能独立写出来：它们是「出过原题」的最直接证据，再考一次的可能性不低。
- **最容易写错的三题**：05430（画树的坐标）、03720（`*` 占位与「只有一个孩子是左子」）、01830（建方程时行列别弄反）。考前各手写一遍。
- **三道「换个数据结构就秒」的题**：03866 单调队列、01703 扩展域并查集、04084 用堆代替队列。记住模板即可。
- **Python 的坑**：03866 数据量 $10^6$ 且内存 64MB，必须一次性读入并用 `array` 存；03882、04084、05467 题面内存限制只有 1–5MB，这是给 C/C++ 定的，OpenJudge 对 Python 的内存统计宽松（历年讲义里 05442 限 10000kB，Python 以 3668kB AC），不必担心。

### 1.3 验证方式

- **测试数据**：jensen（<https://jensen.zhengmao.ltd/>）上 23 题都有 `cs101.openjudge.cn` 的测试数据（`data/openjudge/tests/**/<题号>_made/data/*.in|out`），逐行去掉行末空白后比较，957 个测试点全部一致。
- **两道 cs101 没有的题**，在 jensen 上新建为私有题（见文末附录），并额外做了对拍：
  - 03866 滑动窗口：$n\le12$ 的随机数组与 `min/max` 切片暴力对拍 300 组；$n=10^6$、`int32` 范围的随机数据本机 0.97s、峰值内存约 50MB。
  - 06308 树的转换（多组）：随机生成一般树 → 求 DFS 的 `ud` 串 → 显式建「左儿子右兄弟」二叉树求高度作为暴力，对拍 30 组（每组 1–8 棵树）。

### 1.4 通用 I/O 模板

```python
import sys
data = sys.stdin.buffer.read().split()   # 一次性读入，比逐行 input() 快很多
```

输出同理：结果放进列表，最后 `print('\n'.join(...))` 一次写出。

---

# 2. 第 2 章 线性表

练习：<http://dsa.openjudge.cn/2026dsachapter2/>

## 2.1 02934：字符串插入（Easy）

<http://cs101.openjudge.cn/practice/02934/>

**题意**：每行给出 `str`（长度 ≤ 10）和长度为 3 的 `substr`，把 `substr` 插到 `str` 中 ASCII 码最大的字符后面；最大字符有多个时只看第一个。

**思路**：`max(s)` 得到最大字符，`s.index(...)` 返回它**第一次**出现的位置 $i$，答案是 `s[:i+1] + sub + s[i+1:]`。

**易错点**：输入行数不定，读到文件尾为止；注意跳过空行。

```python
import sys

out = []
for line in sys.stdin.read().split('\n'):
    if not line.strip():
        continue
    s, sub = line.split()
    i = s.index(max(s))                 # max 取 ASCII 最大的字符，index 返回第一次出现的位置
    out.append(s[:i + 1] + sub + s[i + 1:])
print('\n'.join(out))
```

## 2.2 05467：多项式加法（Easy）

<http://cs101.openjudge.cn/practice/05467/>

**题意**：$n$ 组，每组两个多项式，每个多项式是若干「系数 幂」整数对，遇到**幂为负数**的一对就结束（这一对不计入）。输出和多项式，按幂从高到低，每项写成 `[ x y ]`，系数为 0 的项不输出。

**思路**：用字典按幂累加系数，最后按幂降序输出非零项。

**易错点**：

- 结束标志是「**幂**为负」，不是「系数为负」；结束对的系数可以是任意值（样例里是 `8 -8`、`0 -1`）。
- 同一个多项式里同一幂次可能出现多次，也要合并。
- 按**整数流**读，不要按行切：一个多项式写在一行，但流式读法不依赖这一点，更稳妥。
- 输出格式是 `[ 2 20 ] [ 2 19 ] ...`，方括号内侧各有一个空格，每项后面跟一个空格（测试数据的行末就有这个空格）。

```python
import sys
from collections import defaultdict

data = sys.stdin.read().split()
pos = 0

def read_poly(acc):
    """读一个多项式，遇到幂为负数的整数对就结束（该对不计入）。"""
    global pos
    while True:
        c, e = int(data[pos]), int(data[pos + 1])
        pos += 2
        if e < 0:
            return
        acc[e] += c

n = int(data[pos]); pos += 1
out = []
for _ in range(n):
    acc = defaultdict(int)
    read_poly(acc)
    read_poly(acc)
    out.append(''.join(f'[ {acc[e]} {e} ] ' for e in sorted(acc, reverse=True) if acc[e] != 0))
print('\n'.join(out))
```

## 2.3 07207：神奇的幻方（Medium）

<http://cs101.openjudge.cn/practice/07207/>

**题意**：输入 $N\le20$，用题目给的规则构造 $(2N-1)\times(2N-1)$ 的奇数阶幻方。

**思路**：就是经典的 Siamese 构造法。设阶数 $m=2N-1$，1 放在第一行中间；之后每个数尝试放在上一个数的「右上方」（行号 −1、列号 +1，越界就回绕到另一侧）。若上一个数在**右上角**，或者右上方已被占用，就改放在它的**正下方**。

**易错点**：

- 题目规则 a、b 正好是「行、列分别回绕」，用 `% m` 一句话写完；但右上角那个格子**不能**同时回绕行和列（会落到左下角），要按规则 c 放到正下方——代码里把右上角单独判断。
- 输出的阶数是 $2N-1$ 不是 $N$。

```python
n = int(input())
m = 2 * n - 1
a = [[0] * m for _ in range(m)]
r, c = 0, m // 2                        # 1 写在第一行中间
a[r][c] = 1
for k in range(2, m * m + 1):
    if (r == 0 and c == m - 1) or a[(r - 1) % m][(c + 1) % m]:
        r = r + 1                       # 右上角，或右上方已有数字：写在正下方
    else:
        r, c = (r - 1) % m, (c + 1) % m # 否则写在右上方（越界则回绕）
    a[r][c] = k
print('\n'.join(' '.join(map(str, row)) for row in a))
```

# 3. 第 3 章 栈与队列

练习：<http://dsa.openjudge.cn/2026chapter3/>

## 3.1 03866：滑动窗口（Medium）

<http://dsa.openjudge.cn/2026chapter3/A/>（全局题号 3866）· cs101：<http://cs101.openjudge.cn/practice/31848/>（新发布，见文末附录。cs101 上的 [26978 滑动窗口最大值](http://cs101.openjudge.cn/practice/26978/) 只求最大值，是它的简化版）

**题意**：长度为 $n\le10^6$ 的数组，大小为 $k$ 的窗口从左滑到右，输出每个位置窗口内的最小值（第一行）和最大值（第二行）。

> 练习页面只有题目描述，没给输入输出格式和样例。这是 POJ 2823 *Sliding Window*，格式沿用原题：第一行 $n,k$，第二行 $n$ 个整数；输出两行，分别是 $n-k+1$ 个最小值、$n-k+1$ 个最大值，空格分隔。样例：输入 `8 3` / `1 3 -1 -3 5 3 6 7`，输出 `-1 -3 -3 -3 3 3` / `3 3 5 5 6 7`。

**思路**：单调队列。以最小值为例，队列里存**下标**，对应的值从队头到队尾单调递增：

1. 新元素 $a_i$ 入队前，把队尾所有 $\ge a_i$ 的元素弹掉——它们比 $a_i$ 早离开窗口、又不比 $a_i$ 小，以后永远不会成为最小值；
2. 若队头下标 $\le i-k$，说明已滑出窗口，弹掉；
3. $i\ge k-1$ 时队头就是当前窗口最小值。

每个下标最多进出队各一次，总复杂度 $O(n)$。最大值同理，把比较方向反过来。

**易错点**：

- 队列里存**下标**，用 `队头下标 <= i-k` 判断滑出，最不容易错。如果存值、用「队头 == 刚滑出的 $a_{i-k}$」来判断，入队时就只能弹掉**严格**更大的元素（相等的要留着），否则会把还在窗口里的相等元素误删——jensen 上这种写法 RE。出队条件写成 `< i-k` 会多留一步，WA。
- 内存只有 64MB。Python 里 `split()` 出 $10^6$ 个 `bytes` 对象就要 40MB 以上，普通 `list` 存整数每个约 36 字节。下面的代码分段解析、用 `array('q')` 存数组和答案，峰值约 50MB；朴素写法（全部 `split` + `list`）约 215MB。
- 时限 12s 很宽，Python $O(n)$ 不到 1s；但 $O(nk)$ 的暴力一定超时。

```python
import sys
from array import array
from collections import deque

def main():
    raw = sys.stdin.buffer.read()
    nl = raw.index(b'\n')
    n, k = map(int, raw[:nl].split())
    # 内存只有 64MB：先 split 成 10^6 个 bytes 对象要 40MB 以上，
    # 这里分段解析，数组用 array('q') 存（8 字节/个，普通 list 要 36 字节/个）
    a = array('q')
    step = 1 << 20
    pos, total = nl + 1, len(raw)
    while pos < total:
        end = min(total, pos + step)
        while end < total and raw[end] not in b' \r\n\t':
            end += 1                    # 不在数字中间切断
        a.extend(map(int, raw[pos:end].split()))
        pos = end
    del raw
    qmin, qmax = deque(), deque()       # 存下标；qmin 对应的值单调递增，qmax 单调递减
    mins, maxs = array('q'), array('q')
    for i in range(n):
        x = a[i]
        while qmin and a[qmin[-1]] >= x:
            qmin.pop()
        qmin.append(i)
        while qmax and a[qmax[-1]] <= x:
            qmax.pop()
        qmax.append(i)
        if qmin[0] <= i - k:            # 队头已滑出窗口
            qmin.popleft()
        if qmax[0] <= i - k:
            qmax.popleft()
        if i >= k - 1:
            mins.append(a[qmin[0]])
            maxs.append(a[qmax[0]])
    w = sys.stdout.write
    for arr in (mins, maxs):            # 分段输出，避免一次拼出 10MB 的大字符串
        for j in range(0, len(arr), 65536):
            w((' ' if j else '') + ' '.join(map(str, arr[j:j + 65536])))
        w('\n')

main()
```

## 3.2 05444：堆栈基本操作（Easy · 2023 期末考过）

<http://cs101.openjudge.cn/practice/05444/> · 详见 [历年讲义 §4.1](DSA_previous_exam_solutions.md#41-05444堆栈基本操作2023--easy)

**题意**：$1,2,\dots,n$ 依次进栈，问能否得到给定的出栈序列；能则输出操作过程，否则输出 `NO`。

**思路**：模拟。对目标序列的每个数 $x$：若 $x$ 还没进栈，就把下一个要进栈的数一直 PUSH 到 $x$，再 POP；若 $x$ 已经进过栈，它必须正好是栈顶，否则 `NO`。

**易错点**：序列中可能有不在 $1..n$ 内的数（题目提示），要输出 `NO`；**判定失败时不能输出任何操作**，所以操作要先存进列表，最后再统一输出。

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

## 3.3 03882：中缀表达式的值（Medium）

<http://cs101.openjudge.cn/practice/03882/>

**题意**：$N$ 个只含正整数、`+-*/` 和括号的中缀表达式（长度 ≤ 600），求值；除法按 C++ 的 `int / int`。

**思路**：双栈法（调度场算法边转边算）。扫描表达式：

- 数字：读完整个多位数，压入数栈；
- `(`：压入符号栈；
- `)`：不断弹出运算符计算，直到遇到 `(`；
- 运算符：只要符号栈顶不是 `(` 且优先级 **≥** 当前运算符，就先弹出来算（`≥` 保证左结合），然后把当前运算符压栈。

最后把符号栈里剩下的运算符算完。

**易错点**：

- **C++ 的整数除法向 0 取整**，Python 的 `//` 向下取整。$-7/2$ 在 C++ 里是 $-3$，在 Python 里 `-7//2 == -4`。中间结果可能为负，必须自己处理符号。
- 数是多位数，不能一个字符一个字符地当操作数。
- 不要用 `eval`：`/` 在 Python 3 里是浮点除法，而且考场上这题的考点就是栈。

```python
import sys

PREC = {'+': 1, '-': 1, '*': 2, '/': 2}

def apply(nums, op):
    b, a = nums.pop(), nums.pop()
    if op == '+': nums.append(a + b)
    elif op == '-': nums.append(a - b)
    elif op == '*': nums.append(a * b)
    else:                               # C++ 的整数除法：向 0 取整
        q = abs(a) // abs(b)
        nums.append(q if (a >= 0) == (b > 0) else -q)

def evaluate(s):
    nums, ops = [], []
    i, n = 0, len(s)
    while i < n:
        ch = s[i]
        if ch.isdigit():
            j = i
            while j < n and s[j].isdigit():
                j += 1
            nums.append(int(s[i:j]))
            i = j
            continue
        if ch == '(':
            ops.append(ch)
        elif ch == ')':
            while ops[-1] != '(':
                apply(nums, ops.pop())
            ops.pop()
        else:                           # 栈顶优先级 >= 当前运算符就先算（左结合）
            while ops and ops[-1] != '(' and PREC[ops[-1]] >= PREC[ch]:
                apply(nums, ops.pop())
            ops.append(ch)
        i += 1
    while ops:
        apply(nums, ops.pop())
    return nums[0]

lines = sys.stdin.read().split()
n = int(lines[0])
print('\n'.join(str(evaluate(e)) for e in lines[1:n + 1]))
```

# 4. 第 4 章 字符串

练习：<http://dsa.openjudge.cn/2026dsachapter4/>

## 4.1 01936：全在其中（Easy）

<http://cs101.openjudge.cn/practice/01936/>

**题意**：判断 $s$ 是否是 $t$ 的子序列（删掉 $t$ 的若干字符得到 $s$），长度均 ≤ $10^5$，多组输入直到文件尾。

**思路**：贪心双指针：在 $t$ 里从左往右找 $s$ 的每个字符，找到就匹配下一个。贪心正确，因为越早匹配，留给后面字符的空间越大。

Python 有一个简洁写法：`it = iter(t); all(c in it for c in s)`。`c in it` 会**消耗**迭代器，直到找到 `c` 为止，下一个字符从这之后接着找，正好就是双指针。

**易错点**：区分大小写（样例 4）；不要用 `s in t`，那是判**子串**。

```python
import sys

def is_subseq(s, t):
    it = iter(t)
    return all(c in it for c in s)      # `c in it` 会消耗迭代器：贪心地在 t 里往后找

data = sys.stdin.read().split()
out = []
for i in range(0, len(data) - 1, 2):
    out.append('Yes' if is_subseq(data[i], data[i + 1]) else 'No')
print('\n'.join(out))
```

## 4.2 02406：字符串乘方（Medium · 2025 期末考过）

<http://cs101.openjudge.cn/practice/02406/> · 详见 [历年讲义 §2.1](DSA_previous_exam_solutions.md#21-02406字符串乘方2025--medium)

**题意**：求最大的 $n$ 使 $s=a^n$，$|s|\le10^6$，以单独一行 `.` 结尾。

**思路**：KMP 的 `next` 数组给出最长真 border $b$，最小周期 $p=n-b$。若 $p\mid n$ 答案是 $n/p$，否则是 1。

**易错点**：串由可打印字符组成，可能含空格，读入只能去掉 `\r`，**不能** `strip()`。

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

## 4.3 05349：合格的字符串（Easy）

<http://cs101.openjudge.cn/practice/05349/>

**题意**：给 $n\le50$ 个只含字母和数字的字符串和一个模板，模板中方括号 `[...]` 表示该位可以是括号内任一字符。输出与模板匹配的字符串的行号和原串。

**思路**：把模板拆成「逐位的字符集合」：普通字符是单元素集合，`[...]` 整体是一个集合。然后长度相等、且每一位都落在对应集合里就合格。

**易错点**：

- **不区分大小写**：样例中模板 `a[a2b]b` 匹配了 `Aab`、`a2B`、`ABB`。比较时统一转小写，但输出要输出**原串**。
- 长度要先比较：方括号只占一位。

```python
import sys

def parse(tpl):
    """把模板拆成逐位的字符集合，方括号整体算一位。统一转小写（匹配不区分大小写）。"""
    res, i = [], 0
    while i < len(tpl):
        if tpl[i] == '[':
            j = tpl.index(']', i)
            res.append(set(tpl[i + 1:j].lower()))
            i = j + 1
        else:
            res.append({tpl[i].lower()})
            i += 1
    return res

data = sys.stdin.read().split()
n = int(data[0])
words, pat = data[1:n + 1], parse(data[n + 1])
out = []
for k, w in enumerate(words, 1):
    if len(w) == len(pat) and all(c in st for c, st in zip(w.lower(), pat)):
        out.append(f'{k} {w}')
print('\n'.join(out))
```

# 5. 第 5 章 二叉树

练习：<http://dsa.openjudge.cn/2026dsachapter5/>

## 5.1 05414：由中根序列和后根序列重建二叉树（Easy · 2024 期末考过）

<http://cs101.openjudge.cn/practice/05414/> · 详见 [历年讲义 §4.2](DSA_previous_exam_solutions.md#42-05414由中根序列和后根序列重建二叉树2024--easy)

**题意**：给中根序列和后根序列，输出前根序列。

**思路**：后根序列的最后一个是根；在中根序列里找到根的位置，左边是左子树、右边是右子树，长度确定后在后根序列里切出对应段，递归。

**易错点**：结点数可能很大，递归会爆栈，下面的代码用显式栈；用字典记录每个值在中根序列中的下标，避免每次 `index` 线性查找。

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

## 5.2 05430：表达式·表达式树·表达式求值（Tough）

<http://cs101.openjudge.cn/practice/05430/>

**题意**：给一个只含小写字母变量、`+-*/` 和括号的中缀表达式（长度 ≤ 50）以及各变量的值。输出三部分：① 后缀表达式；② 把表达式树「画」出来；③ 表达式的值（整除）。

**思路**：

1. **建树**：和 3.3 一样的双栈法，只是数栈里放的是**子树**：弹出一个运算符时，再弹两棵子树，挂成新结点压回去。
2. **后缀表达式**：后序遍历。
3. **画树**：设树高（层数）为 $m$，画布有 $2m-1$ 行。把它想成一棵满二叉树：最底层（第 $m-1$ 层）的结点放在横坐标 $1,3,5,\dots$，每个父结点在两个孩子正中间。于是第 $d$ 层第 $i$ 个位置的横坐标是 $(2i+1)\cdot2^{m-1-d}$；根在 $2^{m-1}$，第 $d$ 层结点到孩子的水平距离是 $2^{m-2-d}$。`/` 画在父结点左边一格，`\` 画在右边一格，只在对应孩子存在时才画。最后每行去掉行末空格。
4. **求值**：后序遍历计算，除法向 0 取整。

**易错点**：

- 行末空格必须去掉（题目明确要求）。
- 画布宽度开到 $2^m$ 就够了，最右边的叶子横坐标是 $2^m-1$。
- 题目里的「树高」是层数；只有一个变量时树高为 1，只输出一行。
- 除法同 3.3：结果可能为负，要向 0 取整，不能直接用 `//`。

```python
import sys

PREC = {'+': 1, '-': 1, '*': 2, '/': 2}

class Node:
    __slots__ = ('v', 'l', 'r')
    def __init__(self, v, l=None, r=None):
        self.v, self.l, self.r = v, l, r

def build(expr):
    """双栈法：操作数栈里放子树，运算符出栈时把两棵子树挂到新结点下。"""
    nodes, ops = [], []
    def reduce():
        op = ops.pop(); r = nodes.pop(); l = nodes.pop()
        nodes.append(Node(op, l, r))
    for ch in expr:
        if ch.isalpha():
            nodes.append(Node(ch))
        elif ch == '(':
            ops.append(ch)
        elif ch == ')':
            while ops[-1] != '(':
                reduce()
            ops.pop()
        else:
            while ops and ops[-1] != '(' and PREC[ops[-1]] >= PREC[ch]:
                reduce()
            ops.append(ch)
    while ops:
        reduce()
    return nodes[0]

def postorder(t):
    return '' if t is None else postorder(t.l) + postorder(t.r) + t.v

def height(t):
    return 0 if t is None else 1 + max(height(t.l), height(t.r))

def evaluate(t, val):
    if t.l is None:
        return val[t.v]
    a, b = evaluate(t.l, val), evaluate(t.r, val)
    if t.v == '+': return a + b
    if t.v == '-': return a - b
    if t.v == '*': return a * b
    q = abs(a) // abs(b)                # 整除，舍弃小数部分（向 0 取整）
    return q if (a >= 0) == (b > 0) else -q

def draw(t):
    m = height(t)
    width = 2 ** m
    rows = [[' '] * width for _ in range(2 * m - 1)]
    def put(node, depth, x):            # x：从 1 开始的横坐标
        rows[2 * depth][x - 1] = node.v
        if depth == m - 1:
            return
        d = 2 ** (m - 2 - depth)        # 子结点与父结点的水平距离
        if node.l:
            rows[2 * depth + 1][x - 2] = '/'
            put(node.l, depth + 1, x - d)
        if node.r:
            rows[2 * depth + 1][x] = '\\'
            put(node.r, depth + 1, x + d)
    put(t, 0, 2 ** (m - 1))
    return [''.join(r).rstrip() for r in rows]

data = sys.stdin.read().split()
root = build(data[0])
n = int(data[1])
val = {data[2 + 2 * i]: int(data[3 + 2 * i]) for i in range(n)}
print(postorder(root))
print('\n'.join(draw(root)))
print(evaluate(root, val))
```

## 5.3 03720：文本二叉树（Medium）

<http://cs101.openjudge.cn/practice/03720/>

**题意**：用若干行文本表示一棵二叉树：每行是若干个 `-` 加一个字母，`-` 的个数是层次；结点的父亲是它上方最近的、层次少 1 的结点；只有右孩子时，左孩子的位置写成 `*`。输出前序、后序、中序遍历，树与树之间空一行。

**思路**：维护一个栈，栈里是从根到当前结点这条路径上的结点（带层次）。读到层次为 $d$ 的行时，把栈里层次 $\ge d$ 的结点弹掉，栈顶就是父亲；把它（或 `*` 对应的空位）追加到父亲的孩子列表。每个结点的孩子列表里，第一个是左孩子，第二个是右孩子。

**易错点**：

- **只有一个孩子时，它是左孩子**（规则 4、5：有右孩子而无左孩子时才会写 `*`）。所以孩子列表补齐到两个，`[0]` 是左、`[1]` 是右。
- `*` 本身也要占父亲的一个孩子位置，但它不入栈。
- 每棵树以单独一行 `0` 结束；两棵树之间输出空行，最后一棵后面不要多空行。

```python
import sys

def solve(lines):
    """lines：一棵树的若干行。返回 (前序, 后序, 中序)。"""
    ch = {}                             # 结点 -> [左, 右]，'*' 记为 None
    stack = []                          # (层次, 结点)：当前这条从根下来的路径
    root = lines[0]
    for line in lines:
        dep = len(line) - 1
        c = line[-1]
        while stack and stack[-1][0] >= dep:
            stack.pop()
        if stack:                       # 父结点是前面最近的、层次为 dep-1 的结点
            ch[stack[-1][1]].append(None if c == '*' else c)
        if c != '*':
            ch[c] = []
            stack.append((dep, c))
    pre, post, ino = [], [], []
    def dfs(u):
        if u is None:
            return
        kids = ch[u] + [None, None]     # 只有一个子结点时它是左子
        pre.append(u)
        dfs(kids[0]); ino.append(u); dfs(kids[1])
        post.append(u)
    dfs(root)
    return ''.join(pre), ''.join(post), ''.join(ino)

data = sys.stdin.read().split()
n = int(data[0])
pos, out = 1, []
for _ in range(n):
    tree = []
    while data[pos] != '0':
        tree.append(data[pos]); pos += 1
    pos += 1
    out.append('\n'.join(solve(tree)))
print('\n\n'.join(out))
```

# 6. 第 6 章 树

练习：<http://dsa.openjudge.cn/2026dsachapter6/>

## 6.1 06308：树的转换（Medium，多组输入版）

<http://dsa.openjudge.cn/2026dsachapter6/A/>（全局题号 6308）· cs101：<http://cs101.openjudge.cn/practice/31849/>（新发布，见文末附录）· 单组版：<http://cs101.openjudge.cn/practice/04081/>

**题意**：每行一个由 `d`（向下）、`u`（向上）组成的串，表示一棵一般树的 DFS 过程；以 `#` 结束。对每棵树输出 `Tree t: h1 => h2`，$h_1$ 是原树高度，$h_2$ 是用「左儿子右兄弟」转成二叉树后的高度。

> 与 cs101 的 04081 是同一道题的两个版本：04081 只有一棵树、输出 `h1 => h2`；本题多棵树、以 `#` 结束、输出前面带 `Tree t: `。算法完全相同，下面的代码只在读入输出上不同（04081 的代码见 §6.1 末尾说明）。

**思路**：不用真的建树，一遍扫描即可。

- 原树高度 $h_1$：就是 DFS 过程中栈的最大深度。
- 二叉树中，一个结点的**第 $k$ 个孩子**位于父结点下方 $k$ 层（先走一步到左儿子，再沿右兄弟链走 $k-1$ 步）。所以栈里给每个结点记两样东西：它在二叉树中的深度 $bd$、已经有了几个孩子 $c$。遇到 `d`：父结点 $c\mathrel{+}=1$，新结点的 $bd=bd_{\text{父}}+c_{\text{父}}$；遇到 `u`：出栈。$h_2$ 是所有 $bd$ 的最大值。

**易错点**：

- 只记「当前深度 +1」会把 $h_2$ 算成 $h_1$；关键是兄弟越靠后，在二叉树里越深。
- 结点数最多 10000，递归建树在 Python 里可能爆栈；扫描法没有这个问题。

```python
import sys

def heights(s):
    """一遍扫描同时求原树高度 h1 与“左儿子右兄弟”二叉树高度 h2。
    栈里每个元素是 [该结点在二叉树中的深度, 已有的孩子数]。
    原树中第 k 个孩子在二叉树里位于父结点下方 k 层（先走左儿子，再连续走 k-1 次右兄弟）。"""
    stack = [[0, 0]]
    h1 = h2 = 0
    for c in s:
        if c == 'd':
            top = stack[-1]
            top[1] += 1
            nd = top[0] + top[1]
            stack.append([nd, 0])
            h1 = max(h1, len(stack) - 1)
            h2 = max(h2, nd)
        else:
            stack.pop()
    return h1, h2

out = []
for t, line in enumerate(sys.stdin.read().split(), 1):
    if line == '#':
        break
    h1, h2 = heights(line)
    out.append(f'Tree {t}: {h1} => {h2}')
print('\n'.join(out))
```

> 单组版 04081：把最后的循环换成 `h1, h2 = heights(input().strip())` 和 `print(f'{h1} => {h2}')` 即可，已用 jensen 上 04081 的 31 个测试点验证。

## 6.2 01703：发现它，抓住它（Medium）

<http://cs101.openjudge.cn/practice/01703/>

**题意**：$N\le10^5$ 起案件分属两个团伙，按时间顺序处理 $M\le10^5$ 条信息：`D a b` 表示 $a,b$ 不同伙；`A a b` 询问 $a,b$ 是否同伙，回答 `In the same gang.` / `In different gangs.` / `Not sure yet.`。

**思路**：扩展域并查集（「敌人的敌人是朋友」）。开 $2N$ 个点：$x$ 表示「$x$ 在某团伙」，$x+N$ 表示「$x$ 在另一个团伙」。`D a b` 就合并 $(a, b+N)$ 和 $(a+N, b)$。询问时：`find(a)==find(b)` 同伙；`find(a)==find(b+N)` 不同伙；否则不确定。

也可以用带权并查集（权值 = 与根是否同伙，模 2 相加），和历年讲义 §5.7 食物链（模 3）是同一个套路。

**易错点**：

- 多组数据，每组要重新初始化并查集。
- $N,M$ 到 $10^5$、最多 20 组：用一次性读入，`find` 写成迭代式（递归在长链上会爆栈）。

```python
import sys

def main():
    data = sys.stdin.buffer.read().split()
    pos = 0
    t = int(data[pos]); pos += 1
    out = []
    for _ in range(t):
        n, m = int(data[pos]), int(data[pos + 1]); pos += 2
        parent = list(range(2 * n + 1))     # x 表示“案件 x 属于某团伙”，x+n 表示“属于另一个团伙”

        def find(x):
            root = x
            while parent[root] != root:
                root = parent[root]
            while parent[x] != root:        # 路径压缩
                parent[x], x = root, parent[x]
            return root

        for _ in range(m):
            op, a, b = data[pos], int(data[pos + 1]), int(data[pos + 2]); pos += 3
            if op == b'D':                  # a、b 不同伙：a 与 b 的“对立面”同组，反之亦然
                parent[find(a)] = find(b + n)
                parent[find(a + n)] = find(b)
            elif find(a) == find(b):
                out.append('In the same gang.')
            elif find(a) == find(b + n):
                out.append('In different gangs.')
            else:
                out.append('Not sure yet.')
    sys.stdout.write('\n'.join(out) + '\n')

main()
```

## 6.3 02524：宗教信仰（Medium）

<http://cs101.openjudge.cn/practice/02524/>

**题意**：$n\le50000$ 名学生，$m$ 条「$i$ 和 $j$ 信仰相同」，问宗教数目的上限（即连通块个数）。多组数据，以 `0 0` 结束，输出 `Case k: ans`。

**思路**：并查集。初始答案为 $n$，每成功合并一次（两点原本不在同一集合）就减 1。

**易错点**：输出格式 `Case 1: 1`（冒号后有空格）；$m$ 可达 $n(n-1)/2$，要用快速读入。

```python
import sys

def main():
    data = sys.stdin.buffer.read().split()
    pos, case, out = 0, 0, []
    while True:
        n, m = int(data[pos]), int(data[pos + 1]); pos += 2
        if n == 0 and m == 0:
            break
        parent = list(range(n + 1))

        def find(x):
            root = x
            while parent[root] != root:
                root = parent[root]
            while parent[x] != root:
                parent[x], x = root, parent[x]
            return root

        groups = n
        for _ in range(m):
            ra, rb = find(int(data[pos])), find(int(data[pos + 1])); pos += 2
            if ra != rb:                    # 每合并一次，宗教数上限减 1
                parent[ra] = rb
                groups -= 1
        case += 1
        out.append(f'Case {case}: {groups}')
    print('\n'.join(out))

main()
```

# 7. 第 7 章 图

练习：<http://dsa.openjudge.cn/2026dsachapter7/>

## 7.1 05442：兔子与星空（Medium · 2020 期末考过）

<http://cs101.openjudge.cn/practice/05442/> · 详见 [历年讲义 §5.5](DSA_previous_exam_solutions.md#55-05442兔子与星空2020--medium)

**题意**：最多 26 颗星（字母 A 开头），按题目的「邻接表」格式给出边，求最小生成树的权值和。

**思路**：Kruskal：所有边按权值排序，用并查集依次加入不成环的边。

**易错点**：读入格式——每行「字母 $k$ 然后 $k$ 对（字母 权值）」，最后一颗星不单独占一行；按整个 token 流读最省事。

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

## 7.2 05443：兔子与樱花（Medium · 2023 期末考过）

<http://cs101.openjudge.cn/practice/05443/> · 详见 [历年讲义 §5.2](DSA_previous_exam_solutions.md#52-05443兔子与樱花2023--medium)

**题意**：$P<30$ 个地点、$Q<50$ 条无向边，$R$ 次询问两点间最短路，按 `A->(d)->B->(d)->C` 输出路径。

**思路**：Floyd 求全源最短路，同时记录 `nxt[i][j]`（从 $i$ 到 $j$ 的最短路上 $i$ 之后的第一个点），按 `nxt` 一步步还原路径。点数很少，Dijkstra 逐次查询也可以。

**易错点**：起点终点相同时只输出地点名；两点间可能有多条边，取最小。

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

## 7.3 04084：拓扑排序（Easy）

<http://cs101.openjudge.cn/practice/04084/>

**题意**：$v\le100$ 个顶点、$a\le500$ 条弧，输出拓扑序列，**同等条件下编号小的在前**，顶点写成 `v1 v3 ...`。

**思路**：Kahn 算法，只是把队列换成**小根堆**：每次取出的是当前所有入度为 0 的顶点里编号最小的那个。

**易错点**：

- 用普通队列（BFS 序）不满足「编号小的在前」：样例中 1 出队后 2、3、4 并不都是入度 0。
- 输出带 `v` 前缀（题面说「用小写字母」指的就是这个 `v`）。

```python
import sys, heapq

data = sys.stdin.read().split()
v, a = int(data[0]), int(data[1])
adj = [[] for _ in range(v + 1)]
indeg = [0] * (v + 1)
for i in range(a):
    x, y = int(data[2 + 2 * i]), int(data[3 + 2 * i])
    adj[x].append(y)
    indeg[y] += 1
heap = [i for i in range(1, v + 1) if indeg[i] == 0]   # 用小根堆代替队列：同等条件下编号小的先出
heapq.heapify(heap)
order = []
while heap:
    u = heapq.heappop(heap)
    order.append(f'v{u}')
    for w in adj[u]:
        indeg[w] -= 1
        if indeg[w] == 0:
            heapq.heappush(heap, w)
print(' '.join(order))
```

# 8. 第 8 章 排序

练习：<http://dsa.openjudge.cn/2026dsachapter8/>

## 8.1 05472：求逆序对数（Medium · 2022 期末考过）

<http://cs101.openjudge.cn/practice/05472/> · 详见 [历年讲义 §3.1](DSA_previous_exam_solutions.md#31-05472求逆序对数2022--medium)

**题意**：多组数据，每组 $N\le20000$ 个整数，求逆序对个数，$N=0$ 结束。

**思路**：归并排序。合并两个有序段时，若右段元素 $b_j$ 先于左段剩余元素输出，则左段剩下的 `len(left)-i` 个元素都与 $b_j$ 构成逆序对。

**易错点**：时限是**所有测试点合计** 0.5s，不能用 $O(n^2)$ 的冒泡计数；递归深度只有 $\log_2 20000\approx15$，直接递归即可。逆序对数可能超过 $2^{31}$（C++ 要用 `long long`）。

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

## 8.2 03702：距离排序（Easy · 2020 期末考过）

<http://cs101.openjudge.cn/practice/03702/> · 详见 [历年讲义 §3.6](DSA_previous_exam_solutions.md#36-03702距离排序2020--easy)

**题意**：最多 10 个三维点，按距离从大到小输出所有点对，距离相同时保持输入中的先后顺序。

**思路**：按输入顺序生成所有 $(i<j)$ 点对，然后**稳定排序**（Python 的 `sort` 本身稳定），按距离降序。

**易错点**：

- 距离相同的判定要用**平方距离**（整数）比较，不要比较开方后的浮点数。
- 点对的前后顺序是输入顺序，不是坐标大小。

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

## 8.3 01002：方便记忆的电话号码（Easy）

<http://cs101.openjudge.cn/practice/01002/>

**题意**：$n\le10^5$ 个由数字、字母（无 Q、Z）和任意个 `-` 组成的电话号码，转成标准形式 `xxx-xxxx`，按升序输出出现 ≥ 2 次的号码和次数；没有则输出 `No duplicates.`。

**思路**：去掉 `-`，用 `str.translate` 把字母映射成数字，计数后排序输出。

**易错点**：

- 字母表里没有 Q、Z，映射表是 `PRS→7`、`WXY→9`，别按手机键盘写成 `PQRS`、`WXYZ`。
- 输入可能有小写字母（`iPhone-5`），先 `upper()`。
- 标准号码是字符串，按字符串排序即可（长度固定，等价于数值序）；注意前导 0 不能丢，所以别转成整数。

```python
import sys
from collections import Counter

TABLE = str.maketrans('ABCDEFGHIJKLMNOPRSTUVWXY', '222333444555666777888999')

data = sys.stdin.read().split()
n = int(data[0])
cnt = Counter()
for s in data[1:n + 1]:
    d = s.replace('-', '').upper().translate(TABLE)
    cnt[d[:3] + '-' + d[3:]] += 1
dup = [f'{k} {v}' for k, v in sorted(cnt.items()) if v >= 2]
print('\n'.join(dup) if dup else 'No duplicates.')
```

# 9. 第 10–12 章 检索、索引与综合

练习：<http://dsa.openjudge.cn/2026dsachapter101112/>

## 9.1 01035：拼写检查（Medium · 2021 期末考过）

<http://cs101.openjudge.cn/practice/01035/> · 详见 [历年讲义 §2.6](DSA_previous_exam_solutions.md#26-01035拼写检查2021--medium)

**题意**：词典最多 10000 词，查询最多 50 词。查询词在词典里则输出 `x is correct`；否则按词典顺序输出所有与它「删一个字母 / 换一个字母 / 加一个字母」可得的词。

**思路**：先用集合判断是否正确；否则遍历词典，只看长度差 ≤ 1 的词，用双指针判断编辑距离是否恰为 1。

**易错点**：相似词要按**词典中的顺序**输出，不能排序；没有相似词时输出 `x:`（冒号后无空格）。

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

## 9.2 31193：倒排文档（Easy）

<http://cs101.openjudge.cn/practice/31193/>

**题意**：给查询词 $W$、文本行数 $N$、名次 $R$ 和 $N$ 行文本。输出 $W$ 出现在哪些行（升序，无则 `-1`），以及词频排名第 $R$ 的词出现的次数。

**思路**：逐行 `split()`，用 `Counter` 统计全文词频，同时记录 $W$ 出现的行号。词频降序排序后取第 $R$ 个。

**易错点**：

- 「单词」就是按空格切出来的 token，`travelling,` 和 `.` 都算单独的词，**区分大小写**，不要去标点。
- 同频的词按字母序排列，但题目只问次数，所以只需把**次数**降序排列，第 $R$ 个就是答案。
- 一行里 $W$ 出现多次，行号只输出一次。

```python
import sys
from collections import Counter

lines = sys.stdin.read().split('\n')
w = lines[0].strip()
n, r = int(lines[1]), int(lines[2])
cnt = Counter()
rows = []
for i in range(n):
    words = lines[3 + i].split() if 3 + i < len(lines) else []
    cnt.update(words)
    if w in words:
        rows.append(i + 1)
print(' '.join(map(str, rows)) if rows else -1)
freq = sorted(cnt.values(), reverse=True)  # 同频按字母序排，不影响第 R 名的次数
print(freq[r - 1])
```

## 9.3 01830：开关问题（Tough）

<http://cs101.openjudge.cn/practice/01830/>

**题意**：$N<29$ 个开关，操作某个开关会同时翻转与它关联的开关（关联是**有向**的）。每个开关最多操作一次，问从初始状态到目标状态有多少种操作方案（不计顺序）。

**思路**：设 $x_i\in\{0,1\}$ 表示是否操作开关 $i$。开关 $j$ 最终被翻转的次数的奇偶性是 $\bigoplus_i a_{ji}x_i$，其中 $a_{jj}=1$，输入 `I J` 表示 $a_{JI}=1$（操作 $I$ 影响 $J$）。要求它等于 $s_j\oplus t_j$。这是 GF(2) 上的线性方程组 $Ax=b$：

- 高斯消元求秩 $r$；
- 若出现「$0 = 1$」的行，无解；
- 否则有 $N-r$ 个自由变量，方案数 $2^{N-r}$。

$N<29$，每一行可以压成一个整数：低 $N$ 位是系数，第 $N$ 位是常数项，消元就是整数异或。

**易错点**：

- **行列别弄反**：`I J` 是「操作 $I$ 会改变 $J$」，它属于第 $J$ 个方程、第 $I$ 个未知数。样例 2 的关联只有 `1 2`、`2 1`，反过来写也能过，要自己构造非对称的例子检查。
- 别忘了每个开关操作时一定会翻转自己（$a_{jj}=1$）。
- 无解时输出 `Oh,it's impossible~!!`，标点照抄。

```python
import sys

def count_ways(n, start, end, pairs):
    """GF(2) 上解线性方程组 A x = start ^ end。
    第 j 行用一个整数的二进制位表示：第 i 位为 1 表示操作开关 i 会改变开关 j；第 n 位是常数项。"""
    rows = []
    for j in range(n):
        rows.append((1 << j) | ((start[j] ^ end[j]) << n))   # 操作开关 j 一定改变它自己
    for i, j in pairs:
        rows[j - 1] |= 1 << (i - 1)
    rank = 0
    for col in range(n):
        piv = next((r for r in range(rank, n) if rows[r] >> col & 1), None)
        if piv is None:
            continue
        rows[rank], rows[piv] = rows[piv], rows[rank]
        for r in range(n):
            if r != rank and rows[r] >> col & 1:
                rows[r] ^= rows[rank]
        rank += 1
    if any(rows[r] == 1 << n for r in range(rank, n)):     # 0 = 1，无解
        return None
    return 1 << (n - rank)                                  # 自由变量任取

data = sys.stdin.read().split()
pos = 0
k = int(data[pos]); pos += 1
out = []
for _ in range(k):
    n = int(data[pos]); pos += 1
    start = list(map(int, data[pos:pos + n])); pos += n
    end = list(map(int, data[pos:pos + n])); pos += n
    pairs = []
    while True:
        i, j = int(data[pos]), int(data[pos + 1]); pos += 2
        if i == 0 and j == 0:
            break
        pairs.append((i, j))
    ans = count_ways(n, start, end, pairs)
    out.append("Oh,it's impossible~!!" if ans is None else str(ans))
print('\n'.join(out))
```

## 9.4 01610：四分树（Medium）

<http://cs101.openjudge.cn/practice/01610/>

**题意**：$k\le100$ 张 $N\times N$（$N\le512$，2 的幂）的 0/1 图片。按题意建四分树：不全相同的矩阵分成左上、右上、左下、右下四块；全相同的写 `0` 和那个值，否则写 `1`。按**宽度优先**顺序把这些位拼起来，输出对应的十六进制。

**思路**：

- 用二维前缀和 $O(1)$ 判断一个子矩阵的和是否为 0 或等于面积；
- 用队列按 BFS 顺序处理子矩阵，依次追加编码位；
- 最后 `format(int(bits, 2), 'X')` 转成大写十六进制，前导 0 会自动去掉（全 0 图片的编码是 `00`，输出 `0`）。

**易错点**：

- 是 **BFS** 顺序，不是 DFS（先序）顺序——DFS 在样例 3 上会得到不同的结果。
- 四个子块的顺序是左上、右上、左下、右下。
- 十六进制要大写；不要自己补前导 0。

```python
import sys
from collections import deque

def encode(n, g):
    # 二维前缀和：O(1) 判断一个子矩阵是否全 0 / 全 1
    s = [[0] * (n + 1) for _ in range(n + 1)]
    for i in range(n):
        row, prev, cur = g[i], s[i], s[i + 1]
        for j in range(n):
            cur[j + 1] = cur[j] + prev[j + 1] - prev[j] + row[j]
    bits = []
    q = deque([(0, 0, n)])               # 按宽度优先顺序处理每个子矩阵
    while q:
        r, c, size = q.popleft()
        total = s[r + size][c + size] - s[r][c + size] - s[r + size][c] + s[r][c]
        if total == 0 or total == size * size:
            bits.append('0'); bits.append('1' if total else '0')
        else:
            bits.append('1')
            h = size // 2                # 左上、右上、左下、右下
            q.extend([(r, c, h), (r, c + h, h), (r + h, c, h), (r + h, c + h, h)])
    return format(int(''.join(bits), 2), 'X')

data = sys.stdin.buffer.read().split()
pos = 0
k = int(data[pos]); pos += 1
out = []
for _ in range(k):
    n = int(data[pos]); pos += 1
    g = [list(map(int, data[pos + i * n: pos + (i + 1) * n])) for i in range(n)]
    pos += n * n
    out.append(encode(n, g))
print('\n'.join(out))
```

---

## 附：jensen 新增题目

cs101 题库原先没有这两题（03866 在 cs101 是另一道题 *Red and Black*；04081 是单组版）。先在 jensen 上按私有题流程新建，2026-12-02 发布到 cs101 practice：数据 42 个文件逐个回读 sha256 一致，讲义代码以 Python3 真交 Accepted（31848 用时 1056ms、31849 用时 676ms，均为所有测试点合计）。

| 练习 | 题目 | cs101 / jensen | 数据 | 判题结果 |
| :-- | :-- | :-- | :-- | :-- |
| ch3 A | 03866 滑动窗口 | [31848](http://cs101.openjudge.cn/practice/31848/) / 1000016 | 21 组：样例、$k=1$、$k=n$、全相等、单调递增/递减、最值恰好滑出窗口、32 位上下界、$n=10^6$ 三组 | 讲义代码 Accepted；出队边界写成 `< i-k`、队列存值、$O(nk)$ 暴力分别 WA / RE / TLE |
| ch6 A | 06308 树的转换（多组） | [31849](http://cs101.openjudge.cn/practice/31849/) / 1000017 | 21 组：样例、两结点、菊花（$h_2=9999$）、链、最深子树挂在最后一个孩子下、中途回到根、100 棵满 10000 结点的树 | 讲义代码 Accepted；$h_2$ 只加 1、编号从 0 起、只给根累计孩子数均 WA |

题面按 dsa 原题整理；滑动窗口原页面缺输入输出格式和样例，按 POJ 2823 补全，并在提示里写明。

## 附：验证方式

所有代码以 Python 3 运行。脚本对每个测试点运行代码、把输出逐行去掉行末空白后与标准输出比较：

```
02934 40/40  05467 40/40  07207 20/20  05444 67/67  03882 40/40  01936 40/40
02406 40/40  05349 60/60  05414 54/54  05430 41/41  03720 40/40  04081 31/31
01703 40/40  02524 40/40  05442 34/34  05443 31/31  04084 40/40  05472 21/21
03702 52/52  01002 45/45  01035 40/40  31193 40/40  01830 40/40  01610 21/21
03866 21/21（31848）     06308 21/21（31849）
```

（04081 是 06308 的单组版，用来额外验证 06308 的算法。）
