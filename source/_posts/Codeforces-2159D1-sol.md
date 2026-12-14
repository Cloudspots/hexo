---
title: 题解：CF2159D1 Inverse Minimum Partition (Easy Version)
date: 2026-11-16 03:24:29
updated: 2026-11-16 03:24:29
categories:
  - Solution
tags:
  - Solution
  - Codeforces Problem Solution
---

# 题解：CF2159D1 Inverse Minimum Partition (Easy Version)

> 对不起，我又用暴力过题了。

---

考虑 dp，$f_i$ 表示 $1\sim i$ 的答案。

转移是简单的，设 $c(l,r)=\left\lceil\dfrac{a_r}{\min\limits_{k\in [l,r]}a_k}\right\rceil$，则 $f_i=\min\limits_{k\in [0,i)} f_k+c(k+1,i)$。特别地，$f_0=0$。

显然可以单调栈优化一下，去掉一些冗余状态。每次只需要枚举单调栈中的位置即可。

然后你发现它过了？还跑得飞快？

我们声称它是 $O(n(\log n+\log V))$ 的。我用了 ST 表，如果不用（其实可以直接维护 $\min$）还能做到 $O(n\log V)$。

为什么会这样呢，因为 dp 值一定是 $O(\log V)$ 的。所以只有 $O(\log V)$ 种可能，单调栈中自然就只能有 $O(\log V)$ 个数字啦。

这个怎么证明，这个是好证的，因为你只需要给出 dp 值的一个上界，也就只需要给出一个稍微牛一点的方案。

比如说我们每次寻找最后一个 $\le 2\min$ 的数字，它和它左边分为一段，它右边重复上面的过程。一方面每次分段代价最多为 $2$，另一方面每次 $\min$ 一定至少翻倍，所以最多是 $2\log V$，证毕了喵！$\square$

代码是非常好写的喵。

:::info[sub&code]

[sub](https://codeforces.com/contest/2159/submission/398767961)。

```cpp
/*
考虑两段何时合并.

a/b & c/d

不能合并只有当 a<c, b<d 的时候。此时 a/b + c/d -> c/b。

若 a/b + c/d < c/b，则 bc < (c-a)d.

考虑能不能放缩出什么东西。

显然 c >= d。那么必然有 b < c-a，换句话说 a+b<c。

同时 a >= b，那么 2b < c.

好像放缩过头了……这个并没有什么用啊.

来考虑一段何时可以分裂。

……分裂要的是充分条件。上面推的是必要条件啊。

写个暴力看看。
*/
#pragma GCC optimize("Ofast")
#include <cstdio>
#include <algorithm>

using namespace std;

unsigned long long a[400005], dp[400005];
unsigned long long st[25][400005];
unsigned cp[400005];

int main()
{
	int t;
	scanf("%d", &t);
	while(t--)
	{
		int n;
		scanf("%d", &n);
		for(int i=1;i<=n;i++)
		{
			scanf("%lld", a + i);
			st[0][i] = a[i];
		}
		for(int i=1;(1<<i)<=n;i++)
		{
			for(int j=(1<<i);j<=n;j++)
			{
				st[i][j] = min(st[i-1][j], st[i-1][j-(1<<(i-1))]);
			}
		}
		auto qmin = [](int l, int r) { int llen = __lg(r - l + 1); return min(st[llen][l+(1<<llen)-1], st[llen][r]); };
		dp[0] = 0;
		unsigned cur = 0;
		cp[++cur] = 0;
		for(int i=1;i<=n;i++)
		{
			dp[i] = 0x3f3f3f3f3f3f3f3f;
			for(int j=1;j<=cur;j++)
			{
				unsigned long long vq = qmin(cp[j]+1, i);
				dp[i] = min(dp[i], dp[cp[j]] + (a[i] + vq - 1) / vq);
			}
			while(cur && dp[cp[cur]] >= dp[i]) cur--;
			cp[++cur] = i;
		}
		printf("%llu\n", dp[n]);
	}
	return 0;
}
```

:::
