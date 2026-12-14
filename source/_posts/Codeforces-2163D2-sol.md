---
title: 题解：CF2163D2 Diadrash (Hard Version)
date: 2026-11-19 05:24:43
updated: 2026-11-19 05:24:43
categories:
  - Solution
tags:
  - Solution
  - Codeforces Problem Solution
---

# 题解：CF2163D2 Diadrash (Hard Version)

> Stop learning useless algorithms, go and solve some problems, learn how to use binary search.

---

$30$ 大约是 $2\log_2 n+O(1)$。

考虑包含关系的区间一定是大区间更优，所以假设区间没有包含关系。所以最多有 $n$ 个区间。从左到右排序。

注意到如果一个区间在答案左边（且不是最优），则其 $\text{mex}$ 的真实出现位置一定在这个区间右侧；右边同理。

因此我们二分出最后一个 $\text{mex}$ 的出现位置在区间右侧（即，就算把左端点设为 $1$，$\text{mex}$ 也不会增加）的区间（$2\log_2 n$ 次询问），那么答案要么是这个区间要么是这个区间右边的区间。

询问次数 $2\log_2 n+2$，可以通过。

:::info[sub&code]

[sub](https://codeforces.com/contest/2163/submission/399139412)。

```cpp
#include <cstdio>
#include <vector>
#include <cassert>
#include <algorithm>

using namespace std;

pair<int, int> pr[300005];

int main()
{
	int t;
	scanf("%d", &t);
	for(int tid=1;tid<=t;tid++)
	{
		int n, q;
		scanf("%d%d", &n, &q);
		for(int i=1;i<=q;i++)
		{
			scanf("%d%d", &pr[i].first, &pr[i].second);
		}
		sort(pr + 1, pr + q + 1, [](const auto &x, const auto &y) { return x.first < y.first || x.first == y.first && x.second > y.second; });
		int cur = 0;
		int maxr = 0;
		for(int i=1;i<=q;i++)
		{
			if(pr[i].second > maxr)
			{
				maxr = pr[i].second;
				pr[++cur] = pr[i];
				// printf(": %d %d\n", pr[i].first, pr[i].second);
			}
		}
		assert(cur <= n);
		int l = 1, r = cur;
		auto chk = [](int x) { printf("? %d %d\n", pr[x].first, pr[x].second); fflush(stdout); int a; scanf("%d", &a); printf("? 1 %d\n", pr[x].second); fflush(stdout); int b; scanf("%d", &b); return a == b; };
		while(l < r)
		{
			int mid = (l + r + 1) / 2;
			if(chk(mid)) l = mid;
			else r = mid - 1;
		}
		int ans = 0;
		printf("? %d %d\n", pr[l].first, pr[l].second); fflush(stdout);
		scanf("%d", &ans);
		if(l < q)
		{
			printf("? %d %d\n", pr[l+1].first, pr[l+1].second); fflush(stdout);
			int gx;
			scanf("%d", &gx);
			ans = max(ans, gx);
		}
		printf("! %d\n", ans); fflush(stdout);
	}
	return 0;
}
```

:::
