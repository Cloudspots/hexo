---
title: 题解：CF2049F MEX OR Mania
date: 2026-11-22 06:11:56
updated: 2026-11-22 06:11:56
categories:
  - Solution
tags:
  - Solution
  - Codeforces Problem Solution
---

# 题解：CF2049F MEX OR Mania

首先 $\text{mex}-1\le \max\le \text{OR}$。

所以合法当且仅当全部取等，即值域恰好为 $[0,2^k)$。

考虑只有 $\log_2n$ 个 $k$（$>n$ 的数字显然没用），考虑对于每个 $k$ 分别处理。

如果在线做需要区间分裂，虽然能写但是不太好写。所以时光倒流，考虑单点减法。

对于每一段（一段就是一个 $<2^k$ 的极长连续段），我们维护一个桶记录每个数字出现次数。如果 $[0,2^k)$ 出现次数都至少为 $1$ 则这一段合法，贡献为这一段的长度。

考虑段长度只有合并的时候会改变，可以并查集；而合并两个桶本身可以启发式合并（也可以线段树合并）。如果没有触发合并就是单点修改，直接维护即可。对于每个 $k$ 维护多重集代表每一合法段贡献。

考虑用 `unordered_map` 维护桶（值域只有 $n$，卡不掉），做到 $O(n\log^2 n)$（假设 $n,q$ 同阶）。

:::info[sub&code]

[sub](https://codeforces.com/contest/2049/submission/399492354)。

```cpp
#include <map>
#include <set>
#include <cstdio>
#include <cassert>
#include <unordered_map>

using namespace std;

class dsu
{
public:
	int fa[100005];
	int rk[100005];
	int getfa(int x) { while(x != fa[x]) x = fa[x] = fa[fa[x]]; return x; }
	void merge(int x, int y) { if((x = getfa(x)) == (y = getfa(y))) return; if(rk[x] < rk[y]) fa[x] = y; else if(rk[x] > rk[y]) fa[y] = x; else { fa[x] = y; rk[y]++; } }
} ds[17];
int vl[17][100005], vr[17][100005];

long long a[100005];

unordered_map<int, int> mx[17][100005];

class qry { public: int x, v; } qrys[100005];

multiset<int> st[17];

int ans[100005];

int main()
{
	int t;
	scanf("%d", &t);
	while(t--)
	{
		int n, q;
		scanf("%d%d", &n, &q);
		for(int i=1;i<=n;i++)
		{
			scanf("%lld", a + i);
		}
		for(int i=1;i<=q;i++)
		{
			scanf("%d%d", &qrys[i].x, &qrys[i].v);
			a[qrys[i].x] += qrys[i].v;
		}
		for(int wsx=0;wsx<=16;wsx++)
		{
			st[wsx].clear();
			for(int i=1;i<=n;i++)
			{
				mx[wsx][i].clear();
				ds[wsx].fa[i] = i;
				ds[wsx].rk[i] = 0;
				vl[wsx][i] = vr[wsx][i] = i;
			}
			for(int i=2;i<=n;i++)
			{
				if(a[i] < (1 << wsx) && a[i-1] < (1 << wsx))
				{
					int rvl = vl[wsx][ds[wsx].getfa(i-1)];
					ds[wsx].merge(i-1, i);
					vl[wsx][ds[wsx].getfa(i)] = rvl;
					vr[wsx][ds[wsx].getfa(i)] = i;
				}
			}
			for(int i=1;i<=n;i++)
			{
				if(a[i] < (1 << wsx)) mx[wsx][ds[wsx].getfa(i)][a[i]]++;
			}
			for(int i=1;i<=n;i++)
			{
				if(mx[wsx][i].size() == (1 << wsx)) st[wsx].insert(vr[wsx][i] - vl[wsx][i] + 1);
			}
		}
		for(int i=q;i>=1;i--)
		{
			int maxn = 0;
			for(int wsx=0;wsx<=16;wsx++)
			{
				if(!st[wsx].empty()) maxn = max(maxn, *prev(st[wsx].end()));
			}
			ans[i] = maxn;
			if(a[qrys[i].x] - qrys[i].v > n)
			{
				a[qrys[i].x] -= qrys[i].v;
				continue;
			}
			for(int wsx=0;wsx<=16;wsx++)
			{
				if(a[qrys[i].x] - qrys[i].v >= (1 << wsx)) continue;
				if(a[qrys[i].x] < (1 << wsx))
				{
					int pid = ds[wsx].getfa(qrys[i].x);
					if(mx[wsx][pid].size() == (1 << wsx)) st[wsx].erase(st[wsx].find(vr[wsx][pid] - vl[wsx][pid] + 1));
					if(!--mx[wsx][pid][a[qrys[i].x]]) mx[wsx][pid].erase(a[qrys[i].x]);
					mx[wsx][pid][a[qrys[i].x] - qrys[i].v]++;
					if(mx[wsx][pid].size() == (1 << wsx)) st[wsx].insert(vr[wsx][pid] - vl[wsx][pid] + 1);
				}
				else
				{
					bool hl = qrys[i].x > 1 && a[qrys[i].x-1] < (1 << wsx), hr = qrys[i].x < n && a[qrys[i].x+1] < (1 << wsx);
					if(!hl && !hr)
					{
						assert(ds[wsx].getfa(qrys[i].x) == qrys[i].x && vl[wsx][qrys[i].x] == qrys[i].x && vr[wsx][qrys[i].x] == qrys[i].x);
						if(mx[wsx][qrys[i].x].size() == (1 << wsx)) st[wsx].erase(st[wsx].find(1));
						mx[wsx][qrys[i].x][a[qrys[i].x] - qrys[i].v]++;
						if(mx[wsx][qrys[i].x].size() == (1 << wsx)) st[wsx].insert(1);
					}
					else if(!hl)
					{
						int ox = ds[wsx].getfa(qrys[i].x+1);
						int pr = vr[wsx][ox];
						if(mx[wsx][ox].size() == (1 << wsx)) st[wsx].erase(st[wsx].find(vr[wsx][ox] - vl[wsx][ox] + 1));
						ds[wsx].merge(qrys[i].x, qrys[i].x+1);
						int rid = ds[wsx].getfa(qrys[i].x);
						mx[wsx][rid].swap(mx[wsx][ox]);
						mx[wsx][rid][a[qrys[i].x] - qrys[i].v]++;
						vl[wsx][rid] = qrys[i].x; vr[wsx][rid] = pr;
						if(mx[wsx][rid].size() == (1 << wsx)) st[wsx].insert(vr[wsx][rid] - vl[wsx][rid] + 1);
					}
					else if(!hr)
					{
						int ox = ds[wsx].getfa(qrys[i].x-1);
						int pl = vl[wsx][ox];
						if(mx[wsx][ox].size() == (1 << wsx)) st[wsx].erase(st[wsx].find(vr[wsx][ox] - vl[wsx][ox] + 1));
						ds[wsx].merge(qrys[i].x, qrys[i].x-1);
						int rid = ds[wsx].getfa(qrys[i].x);
						mx[wsx][rid].swap(mx[wsx][ox]);
						mx[wsx][rid][a[qrys[i].x] - qrys[i].v]++;
						vl[wsx][rid] = pl; vr[wsx][rid] = qrys[i].x;
						if(mx[wsx][rid].size() == (1 << wsx)) st[wsx].insert(vr[wsx][rid] - vl[wsx][rid] + 1);
					}
					else
					{
						int lo = ds[wsx].getfa(qrys[i].x-1), ro = ds[wsx].getfa(qrys[i].x+1);
						int pl = vl[wsx][lo], pr = vr[wsx][ro];
						if(mx[wsx][lo].size() == (1 << wsx)) st[wsx].erase(st[wsx].find(vr[wsx][lo] - vl[wsx][lo] + 1));
						if(mx[wsx][ro].size() == (1 << wsx)) st[wsx].erase(st[wsx].find(vr[wsx][ro] - vl[wsx][ro] + 1));
						if(mx[wsx][lo].size() < mx[wsx][ro].size()) swap(mx[wsx][lo], mx[wsx][ro]);
						for(const auto &[x, y] : mx[wsx][ro])
						{
							mx[wsx][lo][x] += y;
						}
						mx[wsx][lo][a[qrys[i].x] - qrys[i].v]++;
						ds[wsx].merge(qrys[i].x-1, qrys[i].x);
						ds[wsx].merge(qrys[i].x, qrys[i].x+1);
						int rid = ds[wsx].getfa(qrys[i].x);
						mx[wsx][rid].swap(mx[wsx][lo]);
						vl[wsx][rid] = pl; vr[wsx][rid] = pr;
						if(mx[wsx][rid].size() == (1 << wsx)) st[wsx].insert(vr[wsx][rid] - vl[wsx][rid] + 1);
					}
				}
			}
			a[qrys[i].x] -= qrys[i].v;
		}
		for(int i=1;i<=q;i++)
		{
			printf("%d\n", ans[i]);
		}
	}
	return 0;
}
/*
gpt-4o: 3 8 3 8 4 7 4 7 3 9 8 2 9 2 1 9 2 8 3 8 4 6 7 5 8 4 7 3 8 2 6 2 9 8 1 6 7 2 1 9 2 3 7 3 9 3 7 3 8 7 3 9 8 2 6 7 1 9 1 7 1 9 2 7 3 9 8 4 6 7 4 8 3 7 2 8 2 7 1 8 1 7 9 2 8 7 4 9 2 2 7 4 9 4 7 2 9 1 7 2 9 4 7 3 2 8 1 7 3 9 4 7 4 8 4 5 7 3 8 2 7 2 1 9 8 2 7 4 9 4 7 3 9 2 8 7 2 8 2 4 7 4 9 7 3 9 8 2 7 1 8 2 7 4 9 8 4 7 8 2 8 3 7 8 2 7 2 8 1 2 7 3 9 4 7 2 9 2 8 7 3 4 8 3 8 3 8 2 7 8 2 8 1 7 2 9 8 3 7 8 2 7 2 8 2 8 1 9 1 7 1 9 2 7 3 9 3 4 7 9 4 8 5 0 3 9 8 7 3 0 2 9 2 8 2 7 3 9 3 8 4 9 3 7 2 9 3 7 8 1 9 9 8 3 8 4 9 8 4 9 3 8 2 9 2 7 2 9 3 7 4 9 4 7 4 9 4 7 3 9 2 7 9 2 7 2 9 2 3 7 4 9 7 5 9 4 7 3 2 9 8 7 2 8 7 2 8 2 7 1 8 1 7 8 3 7 3 9 3 9 9 3 9 2 8 2 7 1 6 1 8 1 7 2 9 8 3 8 3 9 4 7 4 8 8 3 8 2 7 1 9 1 7 1 2 9 8 2 7 3 9 8 3 8 3 8 3 8 3 8 2 9 2 8 1 9 1 8 1 9 1 9 1 0 1 9 1 9 2 7 3 4 8 4 6 3 8 7 3 3 8 7 2 8 2 7 1 9 1 2 9 2 7 3 8 4 7 8 3 7 2 8 2 2 7 2 8 8 1 9 8 2 3 4 8 4 8 2 8 3 2 8 3 7 4 8 3 7 2 8 2 3 8 4 8 3 2 7 8 2 9 2 3 9 3 8 2 8 1 8 1 2 3 9 4 8 3 8 2 8 1 9 1 8 1 9 2 7 8 9 1 8 2 9 3 9 3 0 3 9 2 8 7 1 8 3 4 0 3 7 4 7 3 4 7 3 7 8 9 2 9 8 1 3 4
gpt-4o: 4 7 8 9 2 0 1 8 3 1 9 2 8 7 3 4 4 9 2 9 9 8 2 9 1 8 7 3 8 9 7 3 4 9 4 8 3 9 7 2 1 9 7 2 8 9 7 2 3 4 9 3 7 9 2 7 1 9 1 2 7 3 8 4 8 4 5 3 2 1 2 3 4 2 8 3 9 4 8 3 3 8 4 8 7 3 8 2 7 8 1 0 9 2 7 3 9 4 7 4 7 7 4 6 2 3 7 8 2 8 7 4 7 4 9 8 3 9 2 9 9 1 9 7 2 9 2 3 7 4 8 9 3 7 2 8 8 3 7 3 4 6 6 4 6 3 7 8 2 9 0 2 9 4 8 3 9 8 2 7 9 2 8 3 7 3 9 7 2 9 3 8 4 7 3 8 3 1 9 2 9 8 3 7 1 9 8 4 7 2 4 7 3 2 9 1 2 1 7 2 3 6 2 9 2 3 8 1 2 9 8 2 3 7 9 3 7 4 6 2 9 3 1 2 8 3 4 7 3 4 9 4 8 0 2 3 8 3 0 3 4 9 5 9 5 8 8 4 7 6 2 7 3 9 7 8 9 3 9 9 2 3 8 7 1 2 9 3 8 9 2 4 8 0 2 8 3 4 9 8 2 9 2 3 9 8 3 2 7 4 9 8 2 3 7 4 9 2 8 0 1 0 1 0 1 8 8 4 7 5 8 4 7 3 8 8 3 7 2 8 9 9 2 9 2 9 8 1 8 2 8 2 8 3 8 8 7 3 3 7 3 7 3 6 2 7 2 7 2 8 2 9 2 9 4 9 4 8 4 8 2 7 1 8 8 1 9 8 2 3 8 4 3 9 4 7 9 3 8 2 8 2 7 2 8 2 7 8 3 9 8 3 4 8 3 4 9 4 8 4 9 9 2 0 9 1 8 1 9 3 9 4 8 4 9 4 8 9 3 4 7 3 8 2 8 2 8 2 1 8 1 7 1 2 9 3 4 7 2 3 8 1 1 1 3 4 9 1
not like a language model reply: 47 89 20 18 31 92 87 34 49 29 98 29 18 73 89 73 49 48 39 72 19 72 89 72 34 93 79 27 19 12 73 84 84 53 21 23 42 83 94 83 38 48 73 82 78 10 92 73 94 74 77 46 23 78 28 74 74 98 39 29 91 97 29 23 74 89 37 28 83 73 46 64 63 78 29 02 94 83 98 27 92 83 73 97 29 38 47 38 31 92 98 37 19 84 72 47 32 91 21 72 36 29 23 81 29 82 37 93 74 62 93 12 83 47 34 94 80 23 83 03 49 59 58 84 76 27 39 78 93 99 23 87 12 93 89 24 80 28 34 98 29 23 98 32 74 98 23 74 92 80 10 10 18 84 75 84 73 88 37 28 99 29 29 81 82 82 83 88 73 37 37 36 27 27 28 29 29 49 48 48 27 18 81 98 23 84 39 47 93 82 82 72 82 78 39 83 48 34 94 84 99 20 91 81 93 94 84 94 89 34 73 82 82 82 18 17 12 93 47 23 81 11 34 91
gpt-4o: 2 7 0 4 9 7 2 9 4 6 9 0 1 7 4 0 7 4 2 9 5 6 2 6 2 9 4 7 2 9 3 8 9 1 8 9 3 1 4 2 6 8 6 8 9 7 4 1 6 4 9 1 4 1 7 3 9 7 4 2 4 7 2 3 5 6 8 9 7 4 2 4 7 1 9 7 3 1 7 3 1 8 9 4 7 2 2 5 9 7 7 5 9 3 6 8 5 9 2 3 4 7 9 1 3 7 3 3 1 8 3 7 4 5 9 3 5 7 9 3 4 7 8 1 9 3 4 8 7 1 2 9 8 7 3 4 9 2 8 7 9 5 6 9 2 7 4 2 9 3 8 7 4 2 9 4 7 0 1 8 0 1 8 0 3 9 2 8 3 0 1 4 7 4 2 9 5 7 9 2 4 7 0 1 4 6 7 8 3 9 2 0 1 8 3 7 4 9 1 3 1 8 0 8 3 0 1 4 3 8 1 9 2 9 3 7 5 6 5 8 3 2 9 1 7 3 9 5 5 6 8 6 4 7 3 9 2 7 5 9 6 7 4 8 2 6 7 2 0 9 4 1 2 8 5 2 9 8 3 6 3 5 9 2 9 4 1 8 4 1 9 3 6 4 7 5 9 5 3 8 6 9 2 8 1 9 1 5 8 2 6 9 3 6 7 9 1 7 5 1 9 4 1 7 5 9 5 8 2 5 9 2 6 7 2 9 2 7 5 1 9 7 1 4 8 1 7 1 9 4 2 7 5 8 9 2 3 6 7 9 2 7 2 9 5 2 8 4 9 1 4 8 1 8 4 1 7 4 8 1 7 5 2 8 7 2 3 6 9 2 6 8 2 5 9 2 7 9 1 8 4 7 1 4 8 9 3 3 7 9 6 9 3 7 9 3 7 9 2 6 2 8 5 6 2 6 8 6 7 2 6 2 9 2 8 4 9 7 4 8 4 9 6 3 8 3 5 8 2 7 2 8 5 2 7 8 3 8 6 3 7 3 7 2 9 2 8 0 8 2 0 8 3 9 2 7 9 6 2 7 8 2 7 2 5 6 2 8 7 2 8 7 2 9 8 3 7 9 3 4 7 9 4 7 9 5 7 0 5 9 7 9 7 4 9 3 7 8 2 2 9 7 8 2 6 2 7 2 8 6 2 9 7 1 7 1 9 1 0 2 7 9 3 4 5 0 8 9 3 0 2 7 5 9 0 7 9 8 0 7 3 9 7 2 6 2 8 7 9 3 7 9 4 9 7 9 5 7 4 0 8 3 2 7 7 2 6 8 2 7 0 3 0 9 5 0 4 7 9 3 2 2 8 1 8 6 2 8 9 3 7 4 8 0 5 8 0 3 2 8 2 0 7 2 9 8 0 3 8 5 4 7 9 3 6 2 8 7 2 3 1 7 1 8 4 7 1 4 8 1 7 4 2 8 5 7 3 5 8 3 6 8 9 2 6 8 7 8 2 5 8 1 7 4 8 1 9 8 8 7 1 8 1 7 4 7 2 5 6 2 5 8 2 7 2 8 2 7 5 8
*/
```

:::
