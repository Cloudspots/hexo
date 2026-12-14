---
title: 题解：P14350 [JOISC 2019] 合并 / Mergers
date: 2026-11-15 23:17:32
updated: 2026-11-15 23:17:32
categories:
  - Solution
tags:
  - Solution
  - Luogu P Problem Solution
---

# 题解：P14350 [JOISC 2019] 合并 / Mergers

XT-X 过了！

---

首先抽出所有不合法边，即可以分裂的边。

考虑缩点，所有极大的不包含不合法边的连通块即为一个点。得到树 $T'$。

我们声称答案为 $\left\lceil\dfrac{L(T')}{2}\right\rceil$，其中 $L(T')$ 为 $T'$ 的叶子数量。

证明是显然的，每次操作至多减少两个叶子，然后在 $L(T')\ge 3$ 的情况下选择直径就可以恰好减少两个。

实际上并不需要真的缩点，一次 DFS 就可以解决。复杂度为 $O(n\log n)$，瓶颈为找所有不合法边，感觉可以优化到线性。

:::info[rec&code]

[rec](https://www.luogu.com.cn/record/309786770)。

```cpp
// murder.
#include <map>
#include <cstdio>
#include <vector>
#include <bitset>
#include <algorithm>

using namespace std;

const auto U = [](auto x) { return [x](auto ...y) { return x(x, y...); }; };

vector<int> ch[500005];
int deg[500005];
int fa[500005];
map<int, int> mx[500005];
bitset<500005> tfb;
int clr[500005];
int ctt[500005];

int main()
{
	int n, k;
	scanf("%d%d", &n, &k);
	for(int i=2;i<=n;i++)
	{
		int x, y;
		scanf("%d%d", &x, &y);
		ch[x].push_back(y);
		ch[y].push_back(x);
		deg[x]++;
		deg[y]++;
	}
	for(int i=1;i<=n;i++)
	{
		scanf("%d", clr + i);
		ctt[clr[i]]++;
	}
	int rt = 0;
	int lcnt = 0;
	for(int i=1;i<=n;i++)
	{
		if(deg[i] == 1)
		{
			rt = i;
			lcnt++;
		}
	}
	// map<int, int> tl, dr;
	// for(int i=1;i<=n;i++) dr[clr[i]]++;
	U([&](auto &&self, int u) -> void
	{
		if(fa[u])
		{
			ch[u].erase(find(ch[u].begin(), ch[u].end(), fa[u]));
			// if(tl.size() + dr.size() == k) tfb[u] = true;
		}
		int mxs = 0;
		for(int v : ch[u])
		{
			fa[v] = u;
			self(self, v);
			if(!mxs || mx[v].size() > mx[mxs].size()) mxs = v;
		}
		if(mxs) swap(mx[u], mx[mxs]);
		for(int v : ch[u])
		{
			if(v != mxs)
			{
				for(const auto &[x, y] : mx[v])
				{
					if((mx[u][x] += y) == ctt[x]) mx[u].erase(x);
				}
			}
		}
		if((++mx[u][clr[u]]) == ctt[clr[u]]) mx[u].erase(clr[u]);
		// printf("mx[%d].size() = %d\n", u, mx[u].size());
		if(fa[u] && mx[u].empty())
		{
			// printf("error: %d - %d; tfb[%d] = true\n", u, fa[u], u);
			tfb[u] = true;
		}
	})(rt);
	int s = 0;
	U([&](auto &&self, int u, int lc) -> void
	{
		vector<int> vg;
		U([&](auto &&sel, int x) -> void
		{
			for(int y : ch[x])
			{
				if(tfb[y]) vg.push_back(y);
				else sel(sel, y);
			}
		})(u);
		// printf("u = %d, vg: ", u); for(int x : vg) printf("%d ", x); printf("\n");
		// s += (lc ? vg.size() / 2 : (vg.size() + 1) / 2);
		if(lc == 1 && vg.size() == 0 || lc == 0 && vg.size() == 1) s++;
		if(vg.empty()) return;
		for(int x : vg) self(self, x, 1);
	})(rt, 0);
	printf("%d\n", (s+1)/2);
	return 0;
}
/*
每日防伪：

Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,
quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo
consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse
cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non
proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
*/
```

:::
