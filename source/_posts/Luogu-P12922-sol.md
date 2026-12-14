---
title: 题解：P12922 [POI 2021/2022 R3] 流星 / Meteory
date: 2026-11-19 00:48:22
updated: 2026-11-19 00:48:22
categories:
  - Solution
tags:
  - Solution
  - Luogu P Problem Solution
---

# 题解：P12922 [POI 2021/2022 R3] 流星 / Meteory

简单题，但是赛时写了 $1\mathrm h$ 成功没调出来。

---

考虑二分。

维护 Bajtazar 每个时刻能够到达的位置，一定是若干个区间。这些区间每个时刻向左右扩张 $1$，相撞即合并。而每次流行就相当于删掉所有区间和一个指定区间的交。注意维护的是闭区间，删掉的是开区间，即可以删出 $[x,x]$ 这样的东西，而这个东西也会扩张（我不知道我代码在写什么。代码里面是一种类似删除闭区间的东西，但是问题不大，我们把答案增加一点点即可）。

直接维护区间集合。维护一个堆代表事件，每个事件可以是合并两个区间或者落下一颗流星。均摊显然正确。

为了避免使用浮点数运算（这会让 `set` 的查找和二分非常麻烦），我们观察到答案的两倍一定是整数。

证明一下？

考虑答案的两倍是什么意思。其实就是每次删掉的区间长度。

考虑若一个数字是答案，则 check 的过程中必然将至少一个区间删为单点 $[x,x]$，不然可以微调大一点。而如果出现了这样的情况，自然必然是现出现一个 $[n+a,\_]$（$a$ 是答案，$\_$ 是某个数）又被削了一刀，则 $2a$ 必然是整数，证毕。

代码……嗯……

时间复杂度 $O(n\log n\log V)$。

:::info[rec&code]

[rec](https://www.luogu.com.cn/record/310789621)。

作为 Lionblaze，我们建议你不要看这个代码。隔壁 715948 的代码就非常优秀，长度只有我的 $\dfrac{1}{3}$。

```cpp
#include <set>
#include <queue>
#include <cstdio>
#include <utility>
#include <cassert>
#include <algorithm>
#ifndef LB_IS_DEBUGGING
#ifdef assert
#undef assert
#endif
#define assert(...)
#else
#include <signal.h>
#define __debugbreak() raise(SIGTRAP)
#endif

using namespace std;

class met { public: long long t, pos; } mets[200005];

int main()
{
	int n;
	scanf("%d", &n);
	for(int i=1;i<=n;i++)
	{
		/*
		typing practice:

		Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
		tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, 
		quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo
		consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse
		cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non
		proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
		*/
		scanf("%lld%lld", &mets[i].t, &mets[i].pos);
		mets[i].t *= 4;
		mets[i].pos *= 4;
	}
	sort(mets + 1, mets + n + 1, [](const auto &x, const auto &y) { return x.t < y.t; }); // Lorem ipsum dolor sit amet, 
	class px
	{
	public:
		long long ctr, mrd;
		bool operator<(const px &r) const { return ctr < r.ctr; }
	};
	class evt
	{
	public:
		int op;
		long long t, x;
		bool operator<(const evt &r) const { return t < r.t || t == r.t && op < r.op || t == r.t && op == r.op && x < r.x; }
	}; // consectetur adipisicing elit, 
	auto chk = [&](long long rd) -> bool
	{
		// if(rd == 9) __debugbreak();
		set<px> wsx;
		wsx.insert({0, 0});
		set<evt> pq;
		for(int i=1;i<=n;i++) pq.insert({1, (long long)mets[i].t, (long long)mets[i].pos});
		auto cievt = [](px x, px y) -> evt
		{
			if(x.ctr > y.ctr) swap(x, y);
			// x.ctr + x.mrd + t == y.ctr - y.mrd - t
			assert((y.ctr + y.mrd - x.ctr - x.mrd) % 2 == 0);
			// if((y.ctr - y.mrd - x.ctr - x.mrd) / 2 == 4001832172 && (x.ctr + x.mrd + y.ctr - y.mrd) / 2 == 2383088494) __debugbreak();
			// if((y.ctr - y.mrd - x.ctr - x.mrd) / 2 == 4001830000 && (x.ctr + x.mrd + y.ctr - y.mrd) / 2 == 2383090666) __debugbreak();
			return {0, (y.ctr - y.mrd - x.ctr - x.mrd) / 2, (x.ctr + x.mrd + y.ctr - y.mrd) / 2};
		};
		auto lochas = [&](long long t, long long x) // 找到在 t 时刻包含 x 的区间。
		{
			if(wsx.empty()) return wsx.end();
			// center 必然是 x 的 prev/next.
			// 先找到 x 的 upper_bound.
			auto it = wsx.lower_bound({x, -0x3f3f3f3f3f3f3f3f});
			if(it == wsx.end() || it != wsx.begin() && it->ctr - t - it->mrd > x) it = prev(it);
			if(it->ctr - t - it->mrd < x && it->ctr + t + it->mrd > x) return it;
			else return wsx.end();
		};
		auto rmit = [&](set<px>::iterator &it) -> set<px>::iterator
		{
			if(it != wsx.begin()) pq.erase(cievt(*prev(it), *it));
			if(next(it) != wsx.end()) pq.erase(cievt(*it, *next(it)));
			if(it != wsx.begin() && next(it) != wsx.end()) pq.insert(cievt(*prev(it), *next(it)));
			return wsx.erase(it);
		};
		auto ixit = [&](const px &e) -> set<px>::iterator
		{
			assert((e.ctr - e.mrd) % 2 == 0);
			if(wsx.empty()) return wsx.insert(e).first;
			auto nxt = wsx.lower_bound(e);
			if(nxt == wsx.end())
			{
				auto prv = prev(nxt);
				pq.insert(cievt(*prv, e));
				return wsx.insert(e).first;
			}
			assert(nxt->ctr != e.ctr);
			if(nxt == wsx.begin())
			{
				pq.insert(cievt(e, *nxt));
				return wsx.insert(e).first;
			}
			auto prv = prev(nxt);
			pq.erase(cievt(*prv, *nxt));
			pq.insert(cievt(*prv, e));
			pq.insert(cievt(e, *nxt));
			return wsx.insert(e).first;
		};
		while(!pq.empty())
		{
			auto [op, t, x] = *pq.begin();
			pq.erase(pq.begin());
			if(op == 0) // merge
			{
				auto it = wsx.lower_bound({x, 0});
				assert(it != wsx.end() && it != wsx.begin());
				auto ir = prev(it);
#ifdef LB_IS_DEBUGGING
				auto res = cievt(*it, *ir);
				assert(op == res.op && t == res.t && x == res.x);
#endif
				// new center: x; new radius: (t + it->mrd + t + ir->mrd); new radius value: it->mrd + ir->mrd + t.
				px nw = {(it->ctr + it->mrd + ir->ctr - ir->mrd) / 2, it->mrd + ir->mrd + t};
				pq.insert({op, t, x});
#ifdef LB_IS_DEBUGGING
				auto _it = *it, _ir = *ir;
#endif
				rmit(it);
				rmit(ir);
				ixit(nw); // sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
			}
			else // met
			{
				long long pl = x - rd, pr = x + rd;
				// 大概就是，先把被 [pl, pr] 覆盖的全删了，然后包含 pl/pr 的去掉一部分，然后新增/移除一下合并事件。
				// 很难写/tuu
				auto il = wsx.lower_bound({pl, -0x3f3f3f3f3f3f3f3f}), ir = wsx.upper_bound({pr, -0x3f3f3f3f3f3f3f3f});
				if(ir != wsx.begin() && il != wsx.end())
				{
					ir--;
					if(il->ctr - t - il->mrd < pl) il++;
					if(ir->ctr + t + ir->mrd > pr) ir--;
					if(il != wsx.end() && il->ctr + t + il->mrd <= pr)
					{
						ir++;
						if(ir == wsx.end() || il != next(ir))
						{
							while(il != ir)
							{
								il = rmit(il);
							}
						}
					}
				}
				auto zl = lochas(t, pl);
				auto zr = lochas(t, pr);
				if(zl != wsx.end())
				{
					if(zl == zr)
					{
						long long ul = zl->ctr - t - zl->mrd, ur = zl->ctr + t + zl->mrd;
						rmit(zl);
						assert(ul % 2 == pl % 2 && ur % 2 == pr % 2);
						if(ul < pl) ixit({(ul + pl) / 2, (pl - ul) / 2 - t});
						if(ur > pr) ixit({(ur + pr) / 2, (ur - pr) / 2 - t});
						continue;
					}
					long long ul = zl->ctr - t - zl->mrd, ur = pl;
					rmit(zl);
					assert(ul % 2 == ur % 2);
					if(ul < ur) ixit({(ul + ur) / 2, (ur - ul) / 2 - t});
				}
				if(zr != wsx.end())
				{
					long long ul = pr, ur = zr->ctr + t + zr->mrd;
					rmit(zr);
					assert(ul % 2 == ur % 2);
					if(ul < ur) ixit({(ul + ur) / 2, (ur - ul) / 2 - t});
				}
			}
		}
		return !wsx.empty();
	};
	long long l = -1, r = 4999999999;
	while(l < r)
	{
		long long mid = (l + r + 1) / 2;
		if(chk(2 * mid)) l = mid;
		else r = mid - 1;
	}
	printf("%.1Lf\n", 1.0L * (l + 1) / 2);
	return 0;
}
/*
Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod
tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,
quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo
consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse
cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non
proident, sunt in culpa qui officia deserunt mollit anim id est laborum.
*/
```

:::
