---
title: 题解：CF2106G2 Baudelaire (hard version)
date: 2026-11-23 21:35:30
updated: 2026-11-23 21:35:30
categories:
  - Solution
tags:
  - Solution
  - Codeforces Problem Solution
---

# 题解：CF2106G2 Baudelaire (hard version)

猜测限制是 $n+o(n)$。

确定根之后就好做了，花费 $n$ 次询问可以确定所有点的权值。那么考虑 $o(n)$ 次操作确定根。

考虑重心，找出根节点在重心的哪个子树中，然后递归。递归只有 $O(\log n)$ 层，非常优秀，不妨一试。

我们把这个子树中所有点捆起来询问一遍，然后翻转重心的值，然后再询问一遍。

但是一个子树一个子树询问还是太慢了。考虑捆到一起。

直接把整棵树去掉重心询问一次，然后翻转重心再询问一次。

考虑如果重心是根，那么得到的和会变化 $n-1$，我们先把这个判了。如果重心不是根，那我们二分求出在哪个子树中即可。

询问次数是 $n+O(\log^2 n)$ 的（寻找根节点只使用了 $O(\log^2 n)$ 次），显然可以通过。

:::info[sub&code]

[sub](https://codeforces.com/contest/2106/submission/399707531)。

```cpp
#include <cstdio>
#include <vector>
#include <bitset>
#include <algorithm>

using namespace std;

const auto U = [](auto x) { return [x](auto ...y) { return x(x, y...); }; };

vector<int> web[1005];
bitset<1005> fb;
int ans[1005], ks[1005];

int main()
{
	int t;
	scanf("%d", &t);
	while(t--)
	{
		int n;
		scanf("%d", &n);
		for(int i=1;i<=n;i++)
		{
			web[i].clear();
			fb[i] = false;
		}
		for(int i=2;i<=n;i++)
		{
			int u, v;
			scanf("%d%d", &u, &v);
			web[u].push_back(v);
			web[v].push_back(u);
		}
		auto qcent = [](int r) { int s = U([&](auto &&self, int u, int fa) -> int { int ps = 1; for(int v : web[u]) { if(v != fa && !fb[v]) ps += self(self, v, u); } return ps; })(r, -1); return -U([&](auto &&self, int u, int fa) -> int { int maxn = 0, ps = 1; for(int v : web[u]) if(v != fa && !fb[v]) { int res = self(self, v, u); if(res < 0) return res; maxn = max(maxn, res); ps += res; } maxn = max(maxn, s - ps); if(maxn <= s / 2) return -u; else return ps; })(r, -1); };
		auto ext = [](int r) -> vector<int> { vector<int> res; U([&](auto &&self, int u, int fa) -> void { res.push_back(u); for(int v : web[u]) { if(v != fa && !fb[v]) self(self, v, u); }})(r, -1); return res; };
		int rt = U([&](auto &&self, int u) -> int
		{
			u = qcent(u);
			fb[u] = true;
			vector<int> vr;
			vector<vector<int>> exts;
			vector<int> xid, ls;
			for(int v : web[u])
			{
				if(fb[v]) continue;
				exts.push_back(ext(v));
				xid.push_back(v);
				ls.push_back(ls.empty() ? exts.back().size() : ls.back() + exts.back().size());
				for(int g : exts.back()) vr.push_back(g);
			}
			if(xid.empty()) return u;
			int v1;
			printf("? 1 %d", (int)vr.size()); for(int x : vr) printf(" %d", x);
			printf("\n"); fflush(stdout);
			scanf("%d", &v1);
			int v2;
			printf("? 2 %d\n", u); fflush(stdout);
			printf("? 1 %d", (int)vr.size()); for(int x : vr) printf(" %d", x);
			printf("\n"); fflush(stdout);
			scanf("%d", &v2);
			if(2 * vr.size() == abs(v1 - v2)) return u;
			int l = 0, r = xid.size()-1;
			while(l < r)
			{
				int mid = (l + r) / 2;
				int va;
				vector<int> vp;
				for(int i=l;i<=mid;i++) for(int v : exts[i]) vp.push_back(v);
				printf("? 1 %d", (int)vp.size()); for(int x : vp) printf(" %d", x); printf("\n"); fflush(stdout);
				scanf("%d", &va);
				printf("? 2 %d\n", u); fflush(stdout);
				int vb;
				printf("? 1 %d", (int)vp.size()); for(int x : vp) printf(" %d", x); printf("\n"); fflush(stdout);
				scanf("%d", &vb);
				if(abs(va - vb) != 2 * (ls[mid] - (l ? ls[l-1] : 0))) r = mid;
				else l = mid + 1;
			}
			return self(self, xid[l]);
		})(1);
		// printf("! Root: %d\n", rt);
		U([&](auto &&self, int u, int fa) -> void
		{
			printf("? 1 1 %d\n", u); fflush(stdout);
			scanf("%d", ks + u);
			ans[u] = (fa == -1 ? ks[u] : ks[u] - ks[fa]);
			for(int v : web[u])
			{
				if(v != fa) self(self, v, u);
			}
		})(rt, -1);
		printf("! "); for(int i=1;i<=n;i++) printf("%d%c", ans[i], " \n"[i == n]); fflush(stdout);
	}
	return 0;
}
```

:::
