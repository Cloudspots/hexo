---
title: 题解：P12967 [CCO 2025] Tree Decorations
date: 2026-11-17 22:13:46
updated: 2026-11-17 22:13:46
categories:
  - Solution
tags:
  - Solution
  - Luogu P Problem Solution
---

# 题解：P12967 [CCO 2025] Tree Decorations

> 模拟赛时在忘记树哈希的情况下全力冲这个题导致没时间做 T4 同时 T1 挂掉成功在 T1<T2<T4<T3 模拟赛中获得 $30+100+100+0$ 好成绩，而大众分是 $100+100+100+100$。

---

首先容易注意到 $D$ 一定是 $T_{\text{final}}$ 的一个子树。对于判定，抽出 $D$ 的所有子树，从大到小排序，出现次数设为 $c_1,c_2,\dots$。从大到小遍历所有子树，若其 $c\le 0$ 则无解；否则将这个子树的所有子树的 $c$ 减少 $1$。正确性是显然的。

这个东西居然是可以维护的。上一个 dsu on tree 即可。时间复杂度 $O(n\log^2 n)$。

对于统计出现次数，树哈希即可。统计答案去重也要树哈希。

:::info[rec&code]

[rec](https://www.luogu.com.cn/record/310584809)。

```cpp
// destruction
/*
树哈希怎么写来着。

是，所有子树的哈希值求和，然后异或一个值吗。

看起来没有显而易见的 hack，那应该就是这样吧。

欸是还要乘/加一个值吗？

其实应该是求和然后乘一个值吧。嗯。

我应该写双模吗，……我记得树哈希是自然溢出啊。

算了写个双模树哈希吧。
*/
#include <map>
#include <set>
#include <cstdio>
#include <vector>
#include <random>
#include <bitset>
#include <cassert>
#include <algorithm>
#include <unordered_map>

using namespace std;

const auto U = [](auto x) { return [x](auto ...y) { return x(x, y...); }; };

// unsigned long long p1 = 998244853, p2 = 1000000009;
mt19937_64 mt(random_device{}());
// unsigned long long b1 = uniform_int_distribution<unsigned long long>(2, p1 - 1)(mt), b2 = uniform_int_distribution<unsigned long long>(2, p2 - 1)(mt);

unsigned long long v1[500005], v2[500005];

vector<int> ch[500005];
int fa[500005];
long long sz[500005], lsz[500005];
int xid[500005], cnt[500005];
class tri { public: int x, y, z; }; // x: 总出现次数; y: 目前需求量; z: 目前消耗量.
unordered_map<int, tri> mkfs[500005];
multiset<int> dd[500005];
int vmu[500005];
bitset<500005> vp;

int main()
{
	int n, m;
	scanf("%d%d", &n, &m);
	for(int i=2;i<=n;i++)
	{
		int u, v;
		scanf("%d%d", &u, &v);
		ch[u].push_back(v);
		ch[v].push_back(u);
	}
	unsigned long long kv1 = 2 * mt() + 1, kv2 = mt(), kv3 = 2 * mt() + 1, kv4 = mt();
	U([&](auto &&self, int u) -> void
	{
		if(fa[u]) ch[u].erase(find(ch[u].begin(), ch[u].end(), fa[u]));
		sz[u] = 1;
		v1[u] = 1;
		v2[u] = 1;
		for(int v : ch[u])
		{
			fa[v] = u;
			self(self, v);
			v1[u] += v1[v];
			v2[u] += v2[v];
			sz[u] += sz[v];
			lsz[u] += lsz[v];
		}
		lsz[u] += sz[u];
		v1[u] *= kv1;
		v1[u] ^= kv2;
		v2[u] *= kv3;
		v2[u] ^= kv4;
	})(1);
	vector<int> vx;
	for(int i=1;i<=n;i++) vx.push_back(i);
	sort(vx.begin(), vx.end(), [](int x, int y) { return v1[x] < v1[y] || v1[x] == v1[y] && v2[x] < v2[y]; });
	vx.erase(unique(vx.begin(), vx.end(), [](int x, int y) { return v1[x] == v1[y] && v2[x] == v2[y]; }), vx.end());
	for(int i=1;i<=n;i++)
	{
		cnt[xid[i] = lower_bound(vx.begin(), vx.end(), i, [](int x, int y) { return v1[x] < v1[y] || v1[x] == v1[y] && v2[x] < v2[y]; }) - vx.begin() + 1]++;
	}
	int ans = 0;
	U([&](auto &&self, int u) -> void
	{
		int mxk = 0;
		for(int v : ch[u])
		{
			self(self, v);
			if(vmu[v] == 0x3f3f3f3f)
			{
				vmu[u] = 0x3f3f3f3f;
				// return;
			}
			if(!mxk || mkfs[v].size() > mkfs[mxk].size()) mxk = v;
		}
		if(vmu[u] == 0x3f3f3f3f) return;
		if(mxk)
		{
			swap(mkfs[u], mkfs[mxk]);
			swap(dd[u], dd[mxk]);
			vmu[u] = vmu[mxk];
			for(int v : ch[u])
			{
				if(v == mxk) continue;
				for(auto &[x, p] : mkfs[v])
				{
					p.z = p.z + (vmu[v] - vmu[u]) * p.y;
					if(mkfs[u].count(x))
					{
						dd[u].erase(dd[u].find((mkfs[u][x].x - mkfs[u][x].z) / mkfs[u][x].y));
						// if(mkfs[u][x].x != p.x) __debugbreak();
						assert(mkfs[u][x].x == p.x);
						mkfs[u][x].y += p.y;
						mkfs[u][x].z += p.z;
						if(mkfs[u][x].x < 0)
						{
							vmu[u] = 0x3f3f3f3f;
							return;
						}
						dd[u].insert((mkfs[u][x].x - mkfs[u][x].z) / mkfs[u][x].y);
					}
					else
					{
						assert(p.x >= p.z);
						mkfs[u][x] = p;
						dd[u].insert((p.x - p.z) / p.y);
					}
				}
			}
		}
		vmu[u]++;
		mkfs[u][xid[u]] = {cnt[xid[u]], 1, -vmu[u]};
		dd[u].insert(cnt[xid[u]] + vmu[u]);
			// fprintf(stderr, "u = %d\n", u);
			// fprintf(stderr, "structure: \n");
			// U([&](auto &&sel, int x) -> void { for(int y : ch[x]) { fprintf(stderr, "%d --- %d\n", x, y); sel(sel, y); } })(u);
			// fprintf(stderr, "dd: "); for(int x : dd[u]) fprintf(stderr, "%d ", x); fprintf(stderr, "\n");
			// fprintf(stderr, "mkfs: "); for(const auto &[x, p] : mkfs[u]) fprintf(stderr, "{%d, %d, %d} ", p.x, p.y, p.z); fprintf(stderr, "\n");
			// fprintf(stderr, "vmu = %d.\n", vmu[u]);
		if(*dd[u].begin() <= vmu[u])
		{
			// fprintf(stderr, ": %d boom\n", u);
			vmu[u] = 0x3f3f3f3f;
			return;
		}
		if(lsz[u] == n - m)
		{
			// fprintf(stderr, "%d ok (xid = %d)%s.\n", u, xid[u], vp[xid[u]] ? " (duplicated)" : "");
			vp[xid[u]] = true;
			// ans
		}
	})(1);
	for(int i=1;i<=n;i++) if(vp[i]) ans++;
	printf("%d\n", ans);
	return 0;
}
/*
   1
抽一张牌。

   3
抽一张牌，对方抽一张牌。

   1
抽 0 张牌。

   0
抽一张牌，对方抽两张牌。

   0
选择一张手牌置于牌堆底，抽至手牌数 >= 2。

   1
开局直接获胜（需要足够好的运气，或者神秘洗牌方式）。
*/
```

:::
