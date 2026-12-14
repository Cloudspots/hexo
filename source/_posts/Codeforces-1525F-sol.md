---
title: 题解：CF1525F Goblins And Gnomes
date: 2026-12-14 04:55:45
updated: 2026-12-14 04:55:45
categories:
  - Solution
tags:
  - Solution
  - Codeforces Problem Solution
---

# 题解：CF1525F Goblins And Gnomes

> 钦定简单题，${}^*800$！

---

首先图是 DAG，第 $i$ 波输掉当且仅当图（删掉所有封锁边）的最小不相交路径覆盖路径数 $\le i$。

考虑使用二分图最大匹配来刻画最小路径覆盖。相当于最大匹配大小 $\ge n-i$。

每次操作相当于删掉二分图的一个点。

现在有两种情况：

- 某一次得分为 $0$：既然已经是 $0$ 了，就可以在这个时刻把整个图封锁掉，后面必然胜利。而前面的还要特别考虑。
- 没有得分为 $0$：考虑到某一轮得分只和删了多少个点有关，我们首选会让最大匹配减少 $1$ 的点。

这样的点是否一定存在？

事实上，答案是肯定的。我们发现它和 Hall 定理的形式类似，考虑仿照 Hall 定理的证明。考虑左部点必然没有全部匹配上（否则随便删掉一个你就爆了），考虑 $u$ 不在某个最大匹配 $M$ 中且它不是孤点，并考虑它能够通过交错路到达的点集 $S$。和 Hall 定理的证明相同，我们有结论：$S$ 中的点去掉 $u$ 之后，左右两边两两配对。

那么考虑删去一个右部点，那么它原本的配偶 $v$ 需要重新寻找一个配偶，换句话说我们需要找到一条 $v$ 开始的增广路。但是它能够通过交错路到达的点全都在 $S$ 中，而 $S$ 中的右部点全都有配偶了！矛盾，证毕。

这也给了我们一个构造方法：我们只需要求出一个最大匹配，找到任意一个至少有两个邻居的匹配点，若不存在则找到任意一个匹配点即可。

现在回到原题，我们考虑贪心。若某个时刻不合法（最大匹配过大），则至多大 $1$，那么在前面的所有时刻（包括自身）找到行动花费 $y$ 最小的时刻，在那里砍掉一个点。

考虑到由于有 $\text{ReLU}$，所以直接贪心是不正确的。但是只需要小修补就可以了：我们只需要在进行上述贪心的过程中，考虑在这个时刻以这个时刻得分归零的代价终结游戏（后面全拿满）的总得分即可。

时间复杂度 $O(nm)$，若使用 Dinic 则可以做到 $O(m\sqrt n)$。所以何数据范围，这个数据范围是给猜结论的人暴力做的吗。

:::info[rec&code]

$O(nm)$。

[rec](https://codeforces.com/contest/1525/submission/402104569)。

```cpp
#include <cstdio>
#include <vector>
#include <bitset>
#include <cassert>
#include <algorithm>

using namespace std;

const auto U = [](auto x) { return [x](auto ...y) { return x(x, y...); }; };

vector<int> web[105]; // hyw
bitset<105> vis;
int wth[105];
int degx[105];
long long x[55], y[55];
int ctr[55];

int main()
{
	int n, m, k;
	scanf("%d%d%d", &n, &m, &k);
	for(int i=1;i<=m;i++)
	{
		int u, v;
		scanf("%d%d", &u, &v);
		web[u].push_back(v+n);
		web[v+n].push_back(u);
	}
	int cnt = 0;
	for(int i=1;i<=n;i++)
	{
		if(wth[i]) continue;
		for(int j : web[i])
		{
			if(!wth[j])
			{
				wth[i] = j;
				wth[j] = i;
				cnt++;
				break;
			}
		}
	}
	auto lhc = [&](int lst) -> int
	{
		vis.reset();
		auto dfs = U([&](auto &&self, int u, bool fg) -> bool
		{
			vis[u] = true;
			if(!wth[u] && fg)
			{
				cnt++;
				return true;
			}
			if(u > n) return wth[u] && !vis[wth[u]] && self(self, wth[u], true);
			for(int v : web[u])
			{
				if(!vis[v] && v != wth[u] && self(self, v, true))
				{
					wth[u] = v;
					wth[v] = u;
					return true;
				}
			}
			return false;
		});
		for(int i=lst;i<=n;i++) if(!vis[i] && !wth[i] && dfs(i, false)) return i+1;
		return lst+1;
	};
	int lsx = 1;
	while((lsx = lhc(lsx)) <= n);
	vector<int> eraser;
	for(int i=1;i<=2*n;i++)
	{
		if(!wth[i]) continue;
		for(int j : web[i]) if(!wth[j]) degx[i]++;
	}
	for(int _=1;_<=cnt;_++)
	{
		bool fg = true;
		for(int i=1;i<=2*n;i++)
		{
			if(wth[i] && degx[i])
			{
				eraser.push_back(i <= n ? i : -(i-n));
				for(int j : web[wth[i]]) degx[j]++;
				wth[wth[i]] = 0;
				wth[i] = 0;
				// printf("E: %d\n", i <= n ? i : -(i-n));
				fg = false;
				break;
			}
		}
		if(fg)
		{
			for(int i=1;i<=2*n;i++)
			{
				if(wth[i])
				{
					eraser.push_back(i <= n ? i : -(i-n));
					for(int j : web[wth[i]]) degx[j]++;
					wth[wth[i]] = 0;
					wth[i] = 0;
					// printf("E: %d\n", i <= n ? i : -(i-n));
					break;
				}
			}
		}
	}
	assert(eraser.size() == cnt);
	for(int i=1;i<=k;i++) scanf("%lld%lld", x + i, y + i);
	long long minn = 0x3f3f3f3f3f3f3f3f, mpn = 0x3f3f3f3f3f3f3f3f, minx = -1, s = 0;
	for(int i=1;i<=k+1;i++)
	{
		if(s + x[i] < minn)
		{
			minn = s + x[i];
			minx = i;
		}
		mpn = min(mpn, y[i]);
		if(i >= n - cnt)
		{
			s += mpn;
		}
	}
	int curp = 0;
	s = 0; minn = 0x3f3f3f3f3f3f3f3f; mpn = -1;
	for(int i=1;i<minx;i++)
	{
		if(y[i] < minn)
		{
			minn = y[i];
			mpn = i;
		}
		if(i >= n - cnt) ctr[mpn]++;
	}
	vector<int> rops;
	for(int i=1;i<=k;i++)
	{
		if(i == minx) ctr[i] = eraser.size() - curp;
		while(ctr[i]--)
		{
			assert(curp < eraser.size());
			rops.push_back(eraser[curp++]);
		}
		rops.push_back(0);
	}
	printf("%d\n", (int)rops.size());
	for(int x : rops) printf("%d ", x);
	return 0;
}
```

:::
