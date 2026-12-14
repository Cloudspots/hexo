---
title: 题解：P14264 [ROI 2015 Day1] 珍珠刺绣
date: 2026-11-19 00:18:06
updated: 2026-11-19 00:18:06
categories:
  - Solution
tags:
  - Solution
  - Luogu P Problem Solution
---

# 题解：P14264 [ROI 2015 Day1] 珍珠刺绣

简单题。

注意到图是树，考虑点边容斥。点数是好统计的，相当于二维数点。边数分为横着和竖着，设边归属于左/下方的点，也相当于二维数点。而本题可以离线。

时间复杂度 $O(n\log n)$（假设 $a,b,n,q$ 同阶）。

:::info[rec&code]

[rec](https://www.luogu.com.cn/record/310792910)。

```cpp
#include <set>
#include <cstdio>
#include <vector>
#include <cassert>
#include <cstring>
#include <algorithm>
#include <unordered_set>

using namespace std;

class fenwick
{
public:
	int st[150005];
	void vadd(int pos, int val, int n) { do { st[pos] += val; } while((pos += pos & -pos) <= n); }
	int qsum(int pos) { int s = 0; do { s += st[pos]; } while(pos -= pos & -pos); return s; }
} wsx;

pair<int, int> pts[160005], lr[160005], ud[160005];

class qry { public: int op, x, l, r, id; } ptqry[450005], lrqry[450005], udqry[450005];
int ans[150005];

int main()
{
	int h, w, n, q;
	scanf("%d%d%d%d", &h, &w, &n, &q);
	set<pair<int, int>> st;
	int c2 = 0, c3 = 0;
	for(int i=1;i<n;i++)
	{
		char ch;
		int x, y;
		scanf("\n%c%d%d", &ch, &x, &y);
		st.insert({x, y});
		if(ch == 'h')
		{
			ud[++c3] = {x, y};
			st.insert({x+1, y});
		}
		else
		{
			lr[++c2] = {x, y};
			st.insert({x, y+1});
		}
	}
	int c1 = 0;
	for(const auto &x : st) pts[++c1] = x;
	int pv1 = c1 + 2 * q, pv2 = c2 + 2 * q, pv3 = c3 + 2 * q;
	for(int i=1;i<=q;i++)
	{
		int x1, y1, x2, y2;
		scanf("%d%d%d%d", &x1, &y1, &x2, &y2);
		ptqry[2 * i - 1] = {1, x1 - 1, y1, y2, -i};
		ptqry[2 * i] = {1, x2, y1, y2, i};
		lrqry[2 * i - 1] = {1, x1 - 1, y1, y2 - 1, i};
		lrqry[2 * i] = {1, x2, y1, y2 - 1, -i};
		udqry[2 * i - 1] = {1, x1 - 1, y1, y2, i};
		udqry[2 * i] = {1, x2 - 1, y1, y2, -i};
	}
	for(int i=1;i<=c1;i++) ptqry[2 * q + i] = {0, pts[i].first, pts[i].second, 0, 0};
	for(int i=1;i<=c2;i++) lrqry[2 * q + i] = {0, lr[i].first, lr[i].second, 0, 0};
	for(int i=1;i<=c3;i++) udqry[2 * q + i] = {0, ud[i].first, ud[i].second, 0, 0};
	sort(ptqry + 1, ptqry + pv1 + 1, [](const auto &x, const auto &y) { return x.x < y.x || x.x == y.x && x.op < y.op; });
	sort(lrqry + 1, lrqry + pv2 + 1, [](const auto &x, const auto &y) { return x.x < y.x || x.x == y.x && x.op < y.op; });
	sort(udqry + 1, udqry + pv3 + 1, [](const auto &x, const auto &y) { return x.x < y.x || x.x == y.x && x.op < y.op; });
	memset(wsx.st, 0, sizeof wsx.st);
	for(int i=1;i<=pv1;i++)
	{
		if(ptqry[i].op == 0) wsx.vadd(ptqry[i].l, 1, w);
		else
		{
			int res = wsx.qsum(ptqry[i].r) - wsx.qsum(ptqry[i].l - 1);
			if(ptqry[i].id > 0) ans[ptqry[i].id] += res;
			else ans[-ptqry[i].id] -= res;
		}
	}
	memset(wsx.st, 0, sizeof wsx.st);
	for(int i=1;i<=pv2;i++)
	{
		if(lrqry[i].op == 0) wsx.vadd(lrqry[i].l, 1, w);
		else
		{
			int res = wsx.qsum(lrqry[i].r) - wsx.qsum(lrqry[i].l - 1);
			if(lrqry[i].id > 0) ans[lrqry[i].id] += res;
			else ans[-lrqry[i].id] -= res;
		}
	}
	memset(wsx.st, 0, sizeof wsx.st);
	for(int i=1;i<=pv3;i++)
	{
		if(udqry[i].op == 0) wsx.vadd(udqry[i].l, 1, w);
		else
		{
			int res = wsx.qsum(udqry[i].r) - wsx.qsum(udqry[i].l - 1);
			if(udqry[i].id > 0) ans[udqry[i].id] += res;
			else ans[-udqry[i].id] -= res;
		}
	}
	for(int i=1;i<=q;i++) printf("%d\n", ans[i]);
	return 0;
}
// MO-X EMOMOMO
```

:::
