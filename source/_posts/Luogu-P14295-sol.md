---
title: 题解：P14295 [JOI2024 预选赛 R2] 花园 2 / Garden 2
date: 2026-11-17 22:15:46
updated: 2026-12-11 20:40:37
categories:
  - Solution
tags:
  - Solution
  - Luogu P Problem Solution
---

# 题解：P14295 [JOI2024 预选赛 R2] 花园 2 / Garden 2

考虑这个和回文很相似，仔细看对于任意一行，它满足 Manacher 的所有使用条件。因此可以 Manacher。对于判定，预处理每个格子往左上/右上/左下/右下最多能延伸多远即可。

时间复杂度 $O(n^2)$。

:::info[rec&code]

[rec](https://www.luogu.com.cn/record/310584478)。

```cpp
#include <cstdio>
#include <cassert>
#include <algorithm>

using namespace std;

char mp[3505][3505]; // 11MB
unsigned ul[3505][3505], ur[3505][3505], dl[3505][3505], dr[3505][3505]; // 187 MB

unsigned rd[3505];

int main()
{
	unsigned n;
	scanf("%u", &n);
	for(unsigned i=1;i<=n;i++)
	{
        getchar();
		fread(mp[i] + 1, 1, n, stdin);
	}
	for(unsigned i=1;i<=n;i++)
	{
		for(unsigned j=1;j<=n;j++)
		{
			ul[i][j] = (mp[i][j] == mp[i-1][j-1] ? ul[i-1][j-1] + 1 : 0);
			ur[i][j] = (mp[i][j] == mp[i-1][j+1] ? ur[i-1][j+1] + 1 : 0);
		}
	}
	for(unsigned i=n;i>=1;i--)
	{
		for(unsigned j=1;j<=n;j++)
		{
			dl[i][j] = (mp[i][j] == mp[i+1][j-1] ? dl[i+1][j-1] + 1 : 0);
			dr[i][j] = (mp[i][j] == mp[i+1][j+1] ? dr[i+1][j+1] + 1 : 0);
		}
	}
	auto chk = [&](unsigned x, unsigned y1, unsigned y2) { if(y1 < 1 || y2 > n) return false; unsigned spl = (y2 - y1) / 2; return ur[x][y1] >= spl && ul[x][y2] >= spl && dr[x][y1] >= spl && dl[x][y2] >= spl; };
	unsigned maxn = 0;
	for(unsigned i=1;i<=n;i++)
	{
		unsigned pr = 0, px = 0;
		for(unsigned j=1;j<=n;j++)
		{
			// if(i == 11 && j == 5) __debugbreak();
			if(j > pr) rd[j] = 0;
			else rd[j] = min(pr - j, rd[2 * px - j]);
			if(j + rd[j] >= pr)
			{
				while(chk(i, j - rd[j] - 1, j + rd[j] + 1)) rd[j]++;
				pr = j + rd[j];
				px = j;
			}
			maxn = max(maxn, rd[j]);
			// printf("rd[%d][%d] = %d\n", i, j, rd[j]);
		}
	}
	printf("%u\n", 2 * (maxn + 1) * (maxn + 1) - (2 * maxn + 1));
	return 0;
} // dahlia
// 所以，Manacher 更多的是一种思想，而不仅仅是回文串算法。
```

:::
