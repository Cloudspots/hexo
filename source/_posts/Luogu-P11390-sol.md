---
title: '题解：P11390 [COCI 2024/2025 #1] 教师 / Učiteljica'
date: 2026-12-05 00:37:09
updated: 2026-12-05 00:37:09
categories:
  - Solution
tags:
  - Solution
  - Luogu P Problem Solution
---

# 题解：P11390 [COCI 2024/2025 #1] 教师 / Učiteljica

`bitset` 无疑是邪恶的，我们拒绝 `bitset`。

考虑 $k=1$。

枚举是恰好出现一次的是哪个元素。可以得到左右端点的范围。相当于求有多少个左右端点二元组合法。

相当于矩形面积并。

考虑 $k>1$。

现在我们有 $k$ 层，我们把每一层的矩形并起来，然后求交，然后求面积。

直接考虑容斥。线段树维护全局每个子集均为 $0$ 的个数。

恭喜获得超绝 $O(nk2^k\log n)$ 做法（可以优化到 $O(n2^k\log n)$，然而我直接把 $k=4$ 展开了）。能过。

:::info[rec&code]

[rec](https://www.luogu.com.cn/record/313864750)。

```cpp
#include <map>
#include <cstdio>
#include <vector>
#include <algorithm>

using namespace std;

const auto U = [](auto x) { return [x](auto ...y) { return x(x, y...); }; };
const auto getr = [](int l, int r, int id) { return id + ((l + r) / 2 - l + 1) * 2; };

int a[100005];
vector<int> oc[100005];
int cnt[100005], cm[100005];
int ry[100005];

class segtree // 超绝大线段树
{
public:
	class node // 超绝信息维护
	{
	public:
		int m1, a1;
		int m2, a2;
		int m3, a3;
		int m4, a4;
		int c1, c2, c3, c4, c12, c13, c14, c23, c24, c34, c123, c124, c134, c234, c1234;
	} nodes[200005];
	void pushdown(int l, int r, int id) { nodes[id + 1].m1 += nodes[id].a1; nodes[id + 1].a1 += nodes[id].a1; nodes[id + 1].m2 += nodes[id].a2; nodes[id + 1].a2 += nodes[id].a2; nodes[id + 1].m3 += nodes[id].a3; nodes[id + 1].a3 += nodes[id].a3; nodes[id + 1].m4 += nodes[id].a4; nodes[id + 1].a4 += nodes[id].a4; nodes[getr(l, r, id)].m1 += nodes[id].a1; nodes[getr(l, r, id)].a1 += nodes[id].a1; nodes[getr(l, r, id)].m2 += nodes[id].a2; nodes[getr(l, r, id)].a2 += nodes[id].a2; nodes[getr(l, r, id)].m3 += nodes[id].a3; nodes[getr(l, r, id)].a3 += nodes[id].a3; nodes[getr(l, r, id)].m4 += nodes[id].a4; nodes[getr(l, r, id)].a4 += nodes[id].a4; }
	node tmerge(const node &x, const node &y)
	{
		node res{};
		res.m1 = min(x.m1, y.m1);
		res.m2 = min(x.m2, y.m2);
		res.m3 = min(x.m3, y.m3);
		res.m4 = min(x.m4, y.m4);
		res.c1 = (x.m1 == res.m1 ? x.c1 : 0) + (y.m1 == res.m1 ? y.c1 : 0);
		res.c2 = (x.m2 == res.m2 ? x.c2 : 0) + (y.m2 == res.m2 ? y.c2 : 0);
		res.c3 = (x.m3 == res.m3 ? x.c3 : 0) + (y.m3 == res.m3 ? y.c3 : 0);
		res.c4 = (x.m4 == res.m4 ? x.c4 : 0) + (y.m4 == res.m4 ? y.c4 : 0);
		res.c12 = (x.m1 == res.m1 && x.m2 == res.m2 ? x.c12 : 0) + (y.m1 == res.m1 && y.m2 == res.m2 ? y.c12 : 0);
		res.c13 = (x.m1 == res.m1 && x.m3 == res.m3 ? x.c13 : 0) + (y.m1 == res.m1 && y.m3 == res.m3 ? y.c13 : 0);
		res.c14 = (x.m1 == res.m1 && x.m4 == res.m4 ? x.c14 : 0) + (y.m1 == res.m1 && y.m4 == res.m4 ? y.c14 : 0);
		res.c23 = (x.m2 == res.m2 && x.m3 == res.m3 ? x.c23 : 0) + (y.m2 == res.m2 && y.m3 == res.m3 ? y.c23 : 0);
		res.c24 = (x.m2 == res.m2 && x.m4 == res.m4 ? x.c24 : 0) + (y.m2 == res.m2 && y.m4 == res.m4 ? y.c24 : 0);
		res.c34 = (x.m3 == res.m3 && x.m4 == res.m4 ? x.c34 : 0) + (y.m3 == res.m3 && y.m4 == res.m4 ? y.c34 : 0);
		res.c123 = (x.m1 == res.m1 && x.m2 == res.m2 && x.m3 == res.m3 ? x.c123 : 0) + (y.m1 == res.m1 && y.m2 == res.m2 && y.m3 == res.m3 ? y.c123 : 0);
		res.c124 = (x.m1 == res.m1 && x.m2 == res.m2 && x.m4 == res.m4 ? x.c124 : 0) + (y.m1 == res.m1 && y.m2 == res.m2 && y.m4 == res.m4 ? y.c124 : 0);
		res.c134 = (x.m1 == res.m1 && x.m3 == res.m3 && x.m4 == res.m4 ? x.c134 : 0) + (y.m1 == res.m1 && y.m3 == res.m3 && y.m4 == res.m4 ? y.c134 : 0);
		res.c234 = (x.m2 == res.m2 && x.m3 == res.m3 && x.m4 == res.m4 ? x.c234 : 0) + (y.m2 == res.m2 && y.m3 == res.m3 && y.m4 == res.m4 ? y.c234 : 0);
		res.c1234 = (x.m1 == res.m1 && x.m2 == res.m2 && x.m3 == res.m3 && x.m4 == res.m4 ? x.c1234 : 0) + (y.m1 == res.m1 && y.m2 == res.m2 && y.m3 == res.m3 && y.m4 == res.m4 ? y.c1234 : 0);
		return res;
	} // 长官，我们的常数真的对吗
	void pushup(int l, int r, int id) { nodes[id] = tmerge(nodes[id + 1], nodes[getr(l, r, id)]); } // 我们的常数确有问题！
	void build(int n) { U([&](auto &&self, int l, int r, int id) -> void { if(l == r) { nodes[id] = {0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1}; return; } self(self, l, (l + r) / 2, id + 1); self(self, (l + r) / 2 + 1, r, getr(l, r, id)); pushup(l, r, id); })(1, n, 1); }
	void vadd1(int n, int L, int R, int val) { U([&](auto &&self, int l, int r, int vl, int vr, int id) -> void { if(l == vl && r == vr) { nodes[id].a1 += val; nodes[id].m1 += val; return; } pushdown(l, r, id); if(vl <= (l + r) / 2) self(self, l, (l + r) / 2, vl, min(vr, (l + r) / 2), id + 1); if(vr > (l + r) / 2) self(self, (l + r) / 2 + 1, r, max(vl, (l + r) / 2 + 1), vr, getr(l, r, id)); pushup(l, r, id); })(1, n, L, R, 1); }
	void vadd2(int n, int L, int R, int val) { U([&](auto &&self, int l, int r, int vl, int vr, int id) -> void { if(l == vl && r == vr) { nodes[id].a2 += val; nodes[id].m2 += val; return; } pushdown(l, r, id); if(vl <= (l + r) / 2) self(self, l, (l + r) / 2, vl, min(vr, (l + r) / 2), id + 1); if(vr > (l + r) / 2) self(self, (l + r) / 2 + 1, r, max(vl, (l + r) / 2 + 1), vr, getr(l, r, id)); pushup(l, r, id); })(1, n, L, R, 1); }
	void vadd3(int n, int L, int R, int val) { U([&](auto &&self, int l, int r, int vl, int vr, int id) -> void { if(l == vl && r == vr) { nodes[id].a3 += val; nodes[id].m3 += val; return; } pushdown(l, r, id); if(vl <= (l + r) / 2) self(self, l, (l + r) / 2, vl, min(vr, (l + r) / 2), id + 1); if(vr > (l + r) / 2) self(self, (l + r) / 2 + 1, r, max(vl, (l + r) / 2 + 1), vr, getr(l, r, id)); pushup(l, r, id); })(1, n, L, R, 1); }
	void vadd4(int n, int L, int R, int val) { U([&](auto &&self, int l, int r, int vl, int vr, int id) -> void { if(l == vl && r == vr) { nodes[id].a4 += val; nodes[id].m4 += val; return; } pushdown(l, r, id); if(vl <= (l + r) / 2) self(self, l, (l + r) / 2, vl, min(vr, (l + r) / 2), id + 1); if(vr > (l + r) / 2) self(self, (l + r) / 2 + 1, r, max(vl, (l + r) / 2 + 1), vr, getr(l, r, id)); pushup(l, r, id); })(1, n, L, R, 1); }
	// 虚假的猫武士：Warriors
	// 真正的猫武士：猫尾草！
	node qmerged(int n, int L, int R) { return U([&](auto &&self, int l, int r, int vl, int vr, int id) -> node { if(l == vl && r == vr) return nodes[id]; pushdown(l, r, id); node res{-1, 0, -1, 0, -1, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0}; if(vl <= (l + r) / 2) res = tmerge(res, self(self, l, (l + r) / 2, vl, min(vr, (l + r) / 2), id + 1)); if(vr > (l + r) / 2) res = tmerge(res, self(self, (l + r) / 2 + 1, r, max(vl, (l + r) / 2 + 1), vr, getr(l, r, id))); return res; })(1, n, L, R, 1); }
	// 然而猫尾草说过：我不是猫
} seg; // 6KB 线段树

class lp { public: int l, r, ly, val; };
vector<lp> vs[100005];

int main()
{
	int n, k;
	scanf("%d%d", &n, &k);
	for(int i=1;i<=n;i++)
	{
		scanf("%d", a + i);
		oc[a[i]].push_back(i);
	}
	for(int i=1;i<=n;i++)
	{
		if(oc[i].empty()) continue;
		for(int j=0;j<oc[i].size();j++)
		{
			for(int v=1;v<=k;v++)
			{
				if(j + v - 1 >= oc[i].size()) break;
				int ll = (j == 0 ? 1 : oc[i][j-1]+1), lr = oc[i][j];
				int rl = oc[i][j+v-1], rr = (j + v < oc[i].size() ? oc[i][j+v]-1 : n);
				// rect: [ll, lr] * [rl, rr]
				vs[ll].push_back({rl, rr, v, 1});
				vs[lr + 1].push_back({rl, rr, v, -1});
			}
		}
	}
	seg.build(n);
	long long s = 0;
	for(int i=1;i<=n;i++)
	{
		for(const auto &[l, r, ly, v] : vs[i])
		{
			if(ly == 1) seg.vadd1(n, l, r, v);
			if(ly == 2) seg.vadd2(n, l, r, v);
			if(ly == 3) seg.vadd3(n, l, r, v);
			if(ly == 4) seg.vadd4(n, l, r, v);
		} // 巨人僵尸真坏吧
		auto res = seg.qmerged(n, 1, n);
		if(k == 1) s += (res.m1 ? n : n - res.c1); // 直接两发玉米加农炮.jpg
		if(k == 2) s += n - (res.m1 ? 0 : res.c1) - (res.m2 ? 0 : res.c2) + (res.m1 || res.m2 ? 0 : res.c12);
		if(k == 3) s += n - (res.m1 ? 0 : res.c1) - (res.m2 ? 0 : res.c2) - (res.m3 ? 0 : res.c3) + (res.m1 || res.m2 ? 0 : res.c12) + (res.m1 || res.m3 ? 0 : res.c13) + (res.m2 || res.m3 ? 0 : res.c23) - (res.m1 || res.m2 || res.m3 ? 0 : res.c123); // 玉米加农炮把我电脑炸崩了 :(
		if(k == 4) s += n - (res.m1 ? 0 : res.c1) - (res.m2 ? 0 : res.c2) - (res.m3 ? 0 : res.c3) - (res.m4 ? 0 : res.c4) + (res.m1 || res.m2 ? 0 : res.c12) + (res.m1 || res.m3 ? 0 : res.c13) + (res.m1 || res.m4 ? 0 : res.c14) + (res.m2 || res.m3 ? 0 : res.c23) + (res.m2 || res.m4 ? 0 : res.c24) + (res.m3 || res.m4 ? 0 : res.c34) - (res.m1 || res.m2 || res.m3 ? 0 : res.c123) - (res.m1 || res.m2 || res.m4 ? 0 : res.c124) - (res.m1 || res.m3 || res.m4 ? 0 : res.c134) - (res.m2 || res.m3 || res.m4 ? 0 : res.c234) + (res.m1 || res.m2 || res.m3 || res.m4 ? 0 : res.c1234);
	}
	printf("%lld\n", s);
	return 0;
}
```

:::
