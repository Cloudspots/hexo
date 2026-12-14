---
title: 题解：P14296 [JOI2024 预选赛 R2] 高速公路通行费 / Highway Tolls
date: 2026-11-17 22:22:41
updated: 2026-11-17 22:22:41
categories:
  - Solution
tags:
  - Solution
  - Luogu P Problem Solution
---

# 题解：P14296 [JOI2024 预选赛 R2] 高速公路通行费 / Highway Tolls

赛时成功挂掉这个题。

---

考虑没有绝对值且钦定时间从 $0$ 开始怎么做。

dp 一下，$f_{i,j}$ 从 $j$ 经过 $i$ 条边后到 $n$ 的最短路。转移是显然的。

那么回到原题，显然必然有一条边满足在经过这条边（或在这条边的端点）时时间为 $0$。

仔细思考一下，必然存在一个最优解使得 $0$ 时刻发生在这条边的端点处。

> 其实到这一步直接枚举点就可以了，但我没想到。

那么不妨假设 $u\to v$ 这条边，其左边经过 $x$ 条边，右边经过 $y$ 条边。我们先仿照 $f$ 设一个 $g$，代表从 $1$ 到某个节点（而时间流逝也反过来）。转移也是完全类似的，注意要在反图上跑。那么这样的基础贡献是 $g_{x,u}+f_{y,v}+c$。同时经过 $u\to v$ 的时间还要分配给 $f$ 或 $g$，所以是 $g_{x,u}+f_{y,v}+k\min(y,x+1)$。分讨 $x+1$ 和 $y$ 的大小关系即可。我赛时分讨成 $x$ 和 $y$ 的了。

时间复杂度 $O(n(n+m))$。

:::info[rec&code]

[rec](https://www.luogu.com.cn/record/310583728)。

```cpp
#include <cstdio>
#include <vector>
#include <cstring>
#include <cassert>
#include <algorithm>

using namespace std;

class edge { public: int v; long long l, c; };
vector<edge> web[4005];
long long f[4005][4005]; // 122MB
long long g[4005][4005]; // 122MB

int main()
{
	int n, m;
	long long k;
	scanf("%d%d%lld", &n, &m, &k);
	for(int i=1;i<=m;i++)
	{
		int u, v;
		long long l, c;
		scanf("%d%d%lld%lld", &u, &v, &l, &c);
		web[u].push_back({v, l, c});
	}
	memset(f, 0x3f, sizeof f);
	memset(g, 0x3f, sizeof g);
	f[0][n] = 0;
	g[0][1] = 0;
	bool fg = true;
	for(int i=1;i<=n;i++)
	{
		for(int j=1;j<=n;j++)
		{
			for(const auto &[v, l, c] : web[j])
			{
				f[i][j] = min(f[i][j], f[i-1][v] + c + (i-1) * k * l);
				g[i][v] = min(g[i][v], g[i-1][j] + c + i * k * l);
			}
		}
		// for(int j=1;j<=n;j++)
		// {
		// 	printf("g[%d][%d] = %lld\n", i, j, g[i][j]);
		// }
		if(f[i][1] < 0x3f3f3f3f3f3f3f3f) fg = false;
	}
	if(fg)
	{
		printf("-1\n");
		return 0;
	}
	// assert(g[n][n] < 0x3f3f3f3f3f3f3f3f);
	long long minn = 0x3f3f3f3f3f3f3f3f;
	for(int u=1;u<=n;u++)
	{
		for(const auto &[v, l, c] : web[u])
		{
			// g[x][u] & f[y][v].
			// x <= y: 全部分配给 x.
			long long minx = 0x3f3f3f3f3f3f3f3f;
			for(int y=0;y<=n;y++)
			{
				minx = min(minx, g[y][u] + (y + 1) * l * k);
				if(f[y][v] < 0x3f3f3f3f3f3f3f3f && minx < 0x3f3f3f3f3f3f3f3f)
				{
					minn = min(minn, f[y][v] + minx + c);
					// printf("u = %d, v = %d, y = %d, contrib = %lld + %lld + %lld = %lld\n", u, v, y, f[y][v], minx, c, f[y][v] + minx + c);
				}
			}
			// x > y: 全部分配给 y.
			minx = 0x3f3f3f3f3f3f3f3f;
			for(int x=0;x<=n;x++)
			{
				minx = min(minx, f[x][v] + x * l * k);
				if(g[x][u] < 0x3f3f3f3f3f3f3f3f && minx < 0x3f3f3f3f3f3f3f3f)
				{
					minn = min(minn, g[x][u] + minx + c);
					// printf("u = %d, v = %d, l = %lld, c = %lld, x = %d, g[%d][%d] = %lld, minx = %lld, c = %lld, contrib = %lld\n", u, v, l, c, x, x, u, g[x][u], minx, c, g[x][u] + minx + c);
				}
			}
		}
	}
	printf("%lld\n", minn);
	return 0;
}
```

:::
