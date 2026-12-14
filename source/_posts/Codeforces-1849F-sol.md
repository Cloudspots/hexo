---
title: 题解：CF1849F XOR Partition
date: 2026-12-02 00:08:39
updated: 2026-12-02 00:08:39
categories:
  - Solution
tags:
  - Solution
  - Codeforces Problem Solution
---

# 题解：CF1849F XOR Partition

展示指令集！下次时限记得开小一点。

考虑如何计算代价。显然若 $a<b<c$，则 $\min(a\oplus b,b\oplus c)\le a\oplus c$（在 01-Trie 上分讨直接证毕），所以只需要排序后考虑相邻项。

那么考虑 dp，$f_{i,j}$ 表示考虑 $a_{1\dots i}$，其中 $a_{j+1\dots i}$ 在同一组而 $a_j$ 在不同组的最小代价。

状态数你先别急。考虑转移。$i>j+1$ 时 $f_{i,j}=\min(f_{i-1,j},a_{i-1}\oplus a_i)$。$i=j+1$ 时 $f_{i,i-1}=\max\limits_{k<i-1}\min(f_{k,i-1},a_k\oplus a_i)$。

对于 $f_{i-1,i}$（此类状态只有 $O(n)$ 种），我们记录达到最大值的 $k$，用于输出方案。使用滚动数组解决空间问题，现在我们需要：

- 区间对 $\min(f_k,a_k\oplus a_i)$ 求 $\max$，并求位置（即 $\argmax$）。
- 区间对指定的值取 $\max$。
- 单点修改。

我不会啊，这也太难了。这些都是好向量化的，AVX2 一下就解决了。时间复杂度 $O(n^2)$，空间复杂度 $O(n)$。

:::info[sub&code]

[sub](https://codeforces.com/contest/1849/submission/400598587)。

实际运行时间大约 $5.2\mathrm{s}$，~~显然还可以继续优化，比如循环展开两次解决依赖链。没做。~~ 写了一下，发现并没有什么用，主要是内存访问太慢，并且太大甚至把 L3 给爆了。

```cpp
#pragma GCC optimize("Ofast")
#pragma GCC target("avx2")
#include <cmath>
#include <cstdio>
#include <bitset>
#include <vector>
#include <utility>
#include <algorithm>
#include <immintrin.h>

using namespace std;

pair<unsigned, unsigned> vk[200005];
bitset<200005> cs, vx;
unsigned vid[200005];

unsigned __attribute__((__aligned__(256))) a[200005], f[200005];
unsigned fv[200005];

int main()
{
	int n;
	scanf("%d", &n);
	for(int i=1;i<=n;i++)
	{
		scanf("%u", &vk[i].first);
		vk[i].second = i;
	}
	sort(vk + 1, vk + n + 1);
	for(int i=1;i<=n;i++)
	{
		a[i] = vk[i].first;
		vid[i] = vk[i].second;
	}
	f[0] = 0x7fffffffu;
	for(int i=2;i<=n;i++)
	{
		unsigned maxn = f[0], maxv = 0;
		__m256i mxs = _mm256_set1_epi32(f[0]), bv = _mm256_set1_epi32(a[i-1] ^ a[i]), mxv = _mm256_set1_epi32(0), xov = _mm256_set1_epi32(a[i]);
		f[0] = min(f[0], a[i-1] ^ a[i]);
		unsigned j=1;
		for(; j < 8 && j < i-1; j++)
		{
			unsigned val = min(f[j], a[j] ^ a[i]);
			if(val > maxn)
			{
				maxn = val;
				maxv = j;
			}
			f[j] = min(f[j], a[i-1] ^ a[i]);
		}
		__m256i ids = _mm256_set_epi32(j+7, j+6, j+5, j+4, j+3, j+2, j+1, j), vads = _mm256_set1_epi32(8);
		for(; j + 7 < i-1; j += 8)
		{
			__m256i lda = _mm256_load_si256((__m256i *)(a + j));
			__m256i ldf = _mm256_load_si256((__m256i *)(f + j));
			__m256i lv = _mm256_min_epi32(ldf, _mm256_xor_si256(lda, xov));
			__m256i msk = _mm256_cmpgt_epi32(lv, mxs);
			mxs = _mm256_max_epi32(lv, mxs);
			mxv = _mm256_blendv_epi8(mxv, ids, msk);
			_mm256_store_si256((__m256i *)(f + j), _mm256_min_epi32(ldf, bv));
			ids = _mm256_add_epi32(ids, vads);
		}
		unsigned s1[8], s2[8];
		_mm256_storeu_si256((__m256i *)s1, mxs);
		_mm256_storeu_si256((__m256i *)s2, mxv);
		for(int k=0;k<8;k++)
		{
			if(s1[k] > maxn)
			{
				maxn = s1[k];
				maxv = s2[k];
			}
		}
		for(;j<i-1;j++)
		{
			unsigned val = min(f[j], a[j] ^ a[i]);
			if(val > maxn)
			{
				maxn = val;
				maxv = j;
			}
			f[j] = min(f[j], a[i-1] ^ a[i]);
		}
		f[i-1] = maxn;
		fv[i-1] = maxv;
	}
	unsigned maxn = 0, maxv = 0;
	for(int i=1;i<n;i++)
	{
		if(f[i] > maxn)
		{
			maxn = f[i];
			maxv = i;
		}
	}
	vx.flip(n);
	while(maxv)
	{
		vx.flip(maxv);
		maxv = fv[maxv];
	}
	for(int i=n;i>=1;i--) if(vx[i+1]) vx[i].flip();
	for(int i=1;i<=n;i++) if(vx[i]) cs[vid[i]] = true;
	for(int i=1;i<=n;i++) putchar(cs[i] ? '1' : '0');
	return 0;
}
```

:::
