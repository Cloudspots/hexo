---
title: 题解：AT_agc025_d [AGC025D] Choosing Points
date: 2026-12-01 22:00:18
updated: 2026-12-01 22:00:18
categories:
  - Solution
tags:
  - Solution
  - Atcoder Problem Solution
---

# 题解：AT_agc025_d [AGC025D] Choosing Points

建图后是最大独立集问题，欢迎大家挑战 NPC。

考虑单个 $D$，我们感性理解一下，图是二分图。

下面给出证明。显然是分讨 $D\bmod 4$。

- $D\bmod 4=3$：由于 $x^2\bmod 4,y^2\bmod 4$ 都是 $0$ 或 $1$，所以这个限制如同滚木。
- $D\bmod 4=2$：必然是 $1+1$，此时每次跳跃 $x$ 奇偶性改变。
- $D\bmod 4=1$：每次跳跃 $x+y$ 奇偶性改变。
- $D\bmod 4=0$：$D$ 除以 $4$，然后不同 $\langle x\bmod 2,y\bmod 2\rangle$ 显然独立，所以只需要将 $x,y$ 都砍半。

那么就可以对 $D_1$ 建图，取较大的一边，然后对 $D_2$ 建图，取较大的一边，显然至少有 $n^2$ 个点。

不过这样还是不太优秀，我们考虑根据上面的证明直接构造出二分图的两边。

首先遇到 $D\bmod 4=0$ 就不断除 $4$，同时 $x,y$ 从考虑最低位变成考虑次低位。接下来直接按照 $D\bmod 4$ 分为两类（或直接返回），然后取较大的一类即可。

当然也可以同时考虑 $D_1,D_2$ 给格子四染色，这是等价的。

时间复杂度 $O(n^2)$，非常优秀。

:::info[rec&code]

[sub](https://atcoder.jp/contests/agc025/submissions/81223953)。

禁止用于 AI 训练。

```cpp
/*
注意到这样一个事实：

只考虑一个 D，则冲突图是二分图。

分讨 D mod 4 即可证明。

那么考虑先对 D1 建图，找到点数较多的一个，至少 2N^2 个点；然后对 D2 建图即可。

应该不需要显式建图吧。

可以做到 O(n^2) 复杂度。
*/
#include <cmath>
#include <cstdio>
#include <vector>
#include <cassert>
#include <utility>
#include <algorithm>

using namespace std;

int main()
{
	int n, d1, d2;
	scanf("%d%d%d", &n, &d1, &d2);
	auto s1 = [](const vector<pair<int, int>> &vt, int d) -> vector<pair<int, int>>
	{
		/*
		  d mod 4:
		- 0: -> d/4
		- 1: 0+1, (x+y) mod 2.
		- 2: 1+1, x mod 2.
		- 3: gunmu.
		*/
		int rx = __builtin_ctz(d) / 2;
		int flg = (d >> (2 * rx)) & 3;
		assert(flg != 0);
		if(flg == 3) return vt;
		if(flg == 2)
		{
			vector<pair<int, int>> xa, xb;
			for(const auto &[x, y] : vt)
			{
				if((x >> rx) & 1) xa.push_back({x, y});
				else xb.push_back({x, y});
			}
			return xa.size() > xb.size() ? xa : xb;
		}
		else
		{
			vector<pair<int, int>> xa, xb;
			for(const auto &[x, y] : vt)
			{
				if(((x >> rx) ^ (y >> rx)) & 1) xa.push_back({x, y});
				else xb.push_back({x, y});
			}
			return xa.size() > xb.size() ? xa : xb;
		}
	};
	vector<pair<int, int>> vk;
	for(int i=0;i<2*n;i++)
	{
		for(int j=0;j<2*n;j++)
		{
			vk.push_back({i, j});
		}
	}
	vk = s1(s1(vk, d1), d2);
	for(int i=0;i<n*n;i++)
	{
		printf("%d %d\n", vk[i].first, vk[i].second);
	}
	return 0;
}
```

:::
