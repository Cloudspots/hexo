---
title: 题解：P13693 [CEOI 2025] Equal Mex
date: 2026-11-13 23:56:08
updated: 2026-11-13 23:56:08
categories:
  - Solution
tags:
  - Solution
  - Luogu P Problem Solution
---

# 题解：P13693 [CEOI 2025] Equal Mex

> 我拙劣的数据结构技术决定了这个招笑的 $O(n\sqrt{n \log n})$ 做法。

首先显然就是最多能分成多少个 $\text{mex}$ 为询问的区间的 $\text{mex}$ 的子段。有显然的 $O(nq)$ 贪心做法。

欸我连区间 $\text{mex}$ 都不会求。问题不大，这题数据范围小，时限大，可以离线，先上个回滚莫队。

考虑对于区间内 $\text{mex}=k$ 的询问分别处理。设 $f_{k,i}$ 为 $\text{mex}=k$ 的时候 $i$ 最少能跳到哪。

转移是简单的，考虑 $\text{mex}$ 从 $k$ 增加到 $k+1$ 相当于多考虑了 $k$，我们只需要将所有的 $f$ 对于下一个（包括自身）$k$ 的位置取 $\max$ 即可。相当于 $O(n)$ 次区间取 $\max$。

考虑到很多情况下取 $\max$ 的段数少，也就相当于跳的次数少，此时考虑暴力；而少部分情况下取 $\max$ 的次数比较多，此时考虑倍增。

区间取 $\max$ 单点求值使用分块，砍掉一个 $\log$。取阈值 $B=\sqrt{\dfrac{n}{\log n}}$ 得到复杂度 $O(n\sqrt{n\log n})$，可以总时间 $4.76\mathrm{s}$ 通过。

:::info[rec&code]

[rec](https://www.luogu.com.cn/record/309787075)。

```cpp
#include <cmath>
#include <cstdio>
#include <vector>
#include <cstring>
#include <cassert>
#include <utility>
#include <algorithm>

using namespace std;

class qry { public: unsigned l, r, mex, id; } qrys[600005];
vector<unsigned> vqbylbx[600005];
vector<unsigned> vqbymex[400005];
unsigned ans[600005];
unsigned vcnt[600005];
unsigned a[600005];
vector<unsigned> app[600005];

const unsigned vB = 512;

class sqrtblk // 分块块！
{
public:
	unsigned vbmax[600005 / vB + 5];
	unsigned jval[600005 + 2 * vB];
	void vmax(unsigned l, unsigned r, unsigned val)
	{
		unsigned lid = (l + vB - 1) / vB, rid = (r + vB - 1) / vB;
		if(lid == rid)
		{
			for(unsigned i=l;i<=r;i++) jval[i] = max(jval[i], val);
		}
		else
		{
			for(unsigned i=l;i<=lid*vB;i++) jval[i] = max(jval[i], val);
			for(unsigned i=(rid-1)*vB+1;i<=r;i++) jval[i] = max(jval[i], val);
			for(unsigned i=lid+1;i<rid;i++) vbmax[i] = max(vbmax[i], val);
		}
	}
	unsigned qval(unsigned pos) { return max(jval[pos], vbmax[(pos+vB-1)/vB]); }
} wsx;

const unsigned sqval = 128;
unsigned vjmp[25][600005];

vector<int> solve(int n, vector<int> &_a, int q, vector<pair<int, int>> &_qs)
{
	for(unsigned i=1;i<=n;i++)
	{
		a[i] = _a[i-1];
		vcnt[a[i]]++;
		app[a[i]].push_back(i);
	}
	unsigned overmex;
	for(unsigned i=1;;i++)
	{
		if(!vcnt[i])
		{
			overmex = i;
			break;
		}
	}
	for(unsigned i=1;i<=n;i++) vcnt[a[i]]--;
	// 回滚莫队。
	unsigned B = max(1u, (unsigned)(n / sqrtl(q)));
	for(int i=1;i<=q;i++)
	{
		// scanf("%u%u", &qrys[i].l, &qrys[i].r);
		qrys[i].l = _qs[i-1].first;
		qrys[i].r = _qs[i-1].second;
		qrys[i].id = i;
		if(qrys[i].l / B == qrys[i].r / B)
		{
			for(int j=qrys[i].l;j<=qrys[i].r;j++)
			{
				if(a[j] <= B + 5) vcnt[a[j]]++;
			}
			for(int j=1;;j++)
			{
				if(!vcnt[j])
				{
					qrys[i].mex = j;
					break;
				}
			}
			for(int j=qrys[i].l;j<=qrys[i].r;j++)
			{
				if(a[j] <= B + 5) vcnt[a[j]]--;
			}
		}
		else vqbylbx[qrys[i].l / B].push_back(i);
	}
	for(int i=0;i<=n/B;i++)
	{
		if(vqbylbx[i].empty()) continue;
		unsigned vl = max(1u, i * B);
		sort(vqbylbx[i].begin(), vqbylbx[i].end(), [](int x, int y) { return qrys[x].r > qrys[y].r; });
		for(int j=vl;j<=qrys[vqbylbx[i][0]].r;j++)
		{
			vcnt[a[j]]++;
		}
		unsigned kmex;
		for(int j=1;;j++)
		{
			if(!vcnt[j])
			{
				kmex = j;
				break;
			}
		}
		unsigned vr = qrys[vqbylbx[i][0]].r;
		for(int id=0;id<vqbylbx[i].size();id++)
		{
			while(vr > qrys[vqbylbx[i][id]].r)
			{
				if(!--vcnt[a[vr]]) kmex = min(kmex, a[vr]);
				vr--;
			}
			unsigned bmex = kmex;
			for(unsigned g=vl;g<qrys[vqbylbx[i][id]].l;g++)
			{
				if(!--vcnt[a[g]]) kmex = min(kmex, a[g]);
			}
			qrys[vqbylbx[i][id]].mex = kmex;
			kmex = bmex;
			for(unsigned g=vl;g<qrys[vqbylbx[i][id]].l;g++)
			{
				vcnt[a[g]]++;
			}
		}
		while(vr >= vl)
		{
			vcnt[a[vr--]]--;
		}
	}
	// for(int i=1;i<=q;i++)
	// {
	// 	printf("mex of query %d is %u\n", i, qrys[i].mex);
	// } // 看起来对的。
	for(int i=1;i<=q;i++)
	{
		if(qrys[i].l == qrys[i].r) ans[i] = 1;
		else if(qrys[i].mex == 1) ans[i] = qrys[i].r - qrys[i].l + 1;
		else vqbymex[qrys[i].mex].push_back(i);
	}
	for(unsigned i=1;i<=overmex;i++)
	{
		if(!vqbymex[i].empty())
		{
			if(app[i-1].size() > sqval) // binary lifting.
			{
				for(unsigned j=1;j<=n;j++)
				{
					vjmp[0][j] = wsx.qval(j) + 1;
				}
				vjmp[0][n+1] = 0x3f3f3f3f;
				unsigned vlog = 0;
				for(int k=1;;k++)
				{
					if(vjmp[k-1][vjmp[k-1][1]] > n + 1)
					{
						vlog = k-1;
						break;
					}
					for(unsigned j=1;j<=n;j++)
					{
						if(vjmp[k-1][j] <= n) vjmp[k][j] = vjmp[k-1][vjmp[k-1][j]];
						else vjmp[k][j] = 0x3f3f3f3f;
					}
					vjmp[k][n+1] = 0x3f3f3f3f;
				}
				for(unsigned id : vqbymex[i]) // lifting
				{
					unsigned vl = qrys[id].l, vr = qrys[id].r + 1;
					for(int k=vlog;k>=0;k--)
					{
						if(vjmp[k][vl] <= vr)
						{
							ans[id] += (1 << k);
							vl = vjmp[k][vl];
						}
					}
				} // ok.
			}
			else // brute
			{
				for(unsigned id : vqbymex[i])
				{
					unsigned vl = qrys[id].l, vr = qrys[id].r + 1;
					while(true)
					{
						unsigned kr = wsx.qval(vl) + 1;
						if(kr > vr) break;
						ans[id]++;
						vl = kr;
						if(kr == vr) break;
					}
				}
			}
		}
		if(i < overmex)
		{
			if(!app[i].empty()) wsx.vmax(1, app[i][0], app[i][0]);
			for(unsigned id=0;id<app[i].size();id++)
			{
				if(id + 1 == app[i].size())
				{
					if(app[i][id] != n) wsx.vmax(app[i][id]+1, n, 0x3f3f3f3f);
				}
				else wsx.vmax(app[i][id]+1, app[i][id+1], app[i][id+1]);
			}
		}
	}
    vector<int> res;
	for(int i=1;i<=q;i++)
	{
        res.push_back(ans[i]);
	}
    return res;
}
```

:::
