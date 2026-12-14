---
title: '题解：P17138 [KOI 2026 #1] 步道'
date: 2026-12-04 23:24:45
updated: 2026-12-04 23:24:45
categories:
  - Solution
tags:
  - Solution
  - Luogu P Problem Solution
---

# 题解：P17138 [KOI 2026 #1] 步道

考虑笛卡尔树。

我不会啊，这也太难了，虽然好像是板子。

考虑点分治。点分治暴力还是太爽了。

考虑数据结构维护 $f_{m}$ 代表路径最大值 $\le m$ 时的最长长度。线段树，ODT，甚至直接 `map` 都能做。

时间复杂度 $O(n\log^2 n)$。

:::info[rec&code]

[rec](https://www.luogu.com.cn/record/313832182)。

```cpp
#include <map>
#include <bitset>
#include <cstdio>
#include <vector>
#include <algorithm>

using namespace std;

const auto U = [](auto x) { return [x](auto ...y) { return x(x, y...); }; };

long long a[300005], c[300005];
vector<pair<int, long long>> web[300005];
bitset<300005> fb;

int main()
{
	int n;
	scanf("%d", &n);
	for(int i=1;i<=n;i++)
	{
		scanf("%lld", a + i);
	}
	// 垃圾输入格式
	for(int i=1;i<n;i++) scanf("%lld", c + i);
	for(int i=1;i<n;i++)
	{
		long long l;
		scanf("%lld", &l);
		web[i].push_back({c[i], l});
		web[c[i]].push_back({i, l});
	}
	auto cent = [](int x) -> int { int s = U([&](auto &&self, int u, int fa) -> int { int res = 1; for(const auto [v, w] : web[u]) if(v != fa && !fb[v]) res += self(self, v, u); return res; })(x, -1); return -U([&](auto &&self, int u, int fa) -> int { int ps = 1, maxn = 0; for(const auto &[v, w] : web[u]) if(v != fa && !fb[v]) { int r = self(self, v, u); if(r < 0) return r; ps += r; maxn = max(maxn, r); } maxn = max(maxn, s - ps); return maxn <= s / 2 ? -u : ps; })(x, -1); };
	long long ans = -0x3f3f3f3f3f3f3f3f;
	int ansx = 0, ansy = 0;
	U([&](auto &&self, int u) -> void
	{
		u = cent(u);
		fb[u] = true;
		map<long long, pair<long long, int>> mp;
		auto vins = [&](long long mx, long long l, int nx) -> void
		{
			auto ip = mp.upper_bound(mx);
			if(ip != mp.begin())
			{
				ip--;
				long long val = ip->second.first + l - mx;
				if(val > ans)
				{
					ans = val;
					ansx = nx;
					ansy = ip->second.second;
				}
				if(l <= ip->second.first) return;
			}
			mp[mx] = {l, nx};
			auto it = mp.find(mx), ir = next(it);
			if(it != mp.begin() && prev(it)->second.first >= it->second.first)
			{
				mp.erase(it);
				return;
			}
			while(ir != mp.end() && it->second >= ir->second) ir = mp.erase(ir);
		};
		for(int id=0;id<web[u].size();id++)
		{
			const auto &[v, w] = web[u][id];
			if(fb[v]) continue;
			class tri { public: long long mx; long long l; int nx; };
			vector<tri> vp;
			U([&](auto &&sel, int x, int fa, long long mx, long long sl) -> void { mx = max(mx, a[x]); vp.push_back({mx, sl, x}); for(const auto &[y, w] : web[x]) if(y != fa && !fb[y]) sel(sel, y, x, mx, sl + w); })(v, u, a[u], w);
			sort(vp.begin(), vp.end(), [](const auto &x, const auto &y) { return x.mx > y.mx || x.mx == y.mx && x.l > y.l; });
			for(int i=0;i<vp.size();i++)
			{
				if(i == 0 || vp[i].mx != vp[i-1].mx)
				{
					vins(vp[i].mx, vp[i].l, vp[i].nx);
					if(vp[i].l - vp[i].mx > ans)
					{
						ans = vp[i].l - vp[i].mx;
						ansx = u;
						ansy = vp[i].nx;
					}
				}
			}
		}
		mp.clear();
		for(int id=web[u].size()-1;id>=0;id--)
		{
			const auto &[v, w] = web[u][id];
			if(fb[v]) continue;
			class tri { public: long long mx; long long l; int nx; };
			vector<tri> vp;
			U([&](auto &&sel, int x, int fa, long long mx, long long sl) -> void { mx = max(mx, a[x]); vp.push_back({mx, sl, x}); for(const auto &[y, w] : web[x]) if(y != fa && !fb[y]) sel(sel, y, x, mx, sl + w); })(v, u, a[u], w);
			sort(vp.begin(), vp.end(), [](const auto &x, const auto &y) { return x.mx > y.mx || x.mx == y.mx && x.l > y.l; });
			for(int i=0;i<vp.size();i++)
			{
				if(i == 0 || vp[i].mx != vp[i-1].mx)
				{
					vins(vp[i].mx, vp[i].l, vp[i].nx);
					if(vp[i].l - vp[i].mx > ans)
					{
						ans = vp[i].l - vp[i].mx;
						ansx = u;
						ansy = vp[i].nx;
					}
				}
			}
		}
		mp.clear();
		for(const auto &[v, w] : web[u]) if(!fb[v]) self(self, v);
	})(1);
	// printf("%d %d (%lld)\n", ansx, ansy, ans);
	printf("%d %d\n", ansx, ansy);
	return 0;
}
```

:::
