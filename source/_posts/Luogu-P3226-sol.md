---
title: 题解：P3226 [HNOI2012] 集合选数
date: 2026-11-14 20:33:13
updated: 2026-11-14 20:33:13
categories:
  - Solution
tags:
  - Solution
  - Luogu P Problem Solution
---

# 题解：P3226 [HNOI2012] 集合选数

看现在题解区里没有复杂度证明。来写一下。

---

做法：

设 $h(x)$ 为 $x$ 去掉所有质因子 $2,3$ 后的数字。显然 $h$ 不同的数字相互独立，我们考虑 $h$ 相同的数字，方案数乘起来即可。

对于 $h(x)=m$，构造网格 $G_m$，其第 $i$ 行第 $j$ 列（从 $0$ 开始）表示数字 $m2^i3^j$，我们只保留 $\le n$ 的格子。条件相当于选择网格中若干个格子，使得选择的格子两两不相邻的方案数。

考虑状压。考虑到行数有 $\log_2 n$，列数只有 $\log_3 n$，考虑 $f_{i,j}$ 表示考虑后 $i$ 行，且第 $i$ 行的情况为 $j$ 的方案数。

转移是简单的，$f_{i,j}=\displaystyle\sum_{k\cap j=0} f_{i+1,k}$。特别地，若 $j\cup 2j\neq 0$，则说明这一行本身就有相邻的被选中的格子，则 $f_{i,j}=0$。

容易发现 $\displaystyle\sum_{k\cap j=0}f_{i+1,k}$ 是子集和，于是 FMT 一下就可以了。

考虑时间复杂度。构造的网格三行之内列数必然减少，所以单个 $m$ 的总状态数是 $\Theta\left(\left(\dfrac{n}{m}\right)^{\log_3 2}\right)$，总时间复杂度 $\Theta\left(\displaystyle\sum_{i=1}^n \left(\dfrac{n}{i}\right)^{\log_3 2}\log \left(\dfrac{n}{i}\right)\right)$。直接积分可以得到原复杂度为 $\Theta(n)$。

另外有一个观察是，一行有用的状态数是斐波那契数列（比 $2$ 的幂小；这可以直接写出递推式解决，也可以用斐波那契进制得到一个优雅的解释），不知道能不能减小常数（枚举 $m$ 本身就是 $\Theta(n)$ 了，要让复杂度更小不能直接通过优化 dp 解决）。

不过一个优化到亚线性的方法就是注意到很多 $m$ 对应的网格完全相同，只有 $O(\log^2n)$ 种不同的网格，做到 $O(n^{\log_3 2}\text{polylog}(n))$。

:::info[rec&code]
[rec](https://www.luogu.com.cn/record/310039171)。换成 C 就可以跑到 $33\mathrm{ms}$，拿下最优解。

```cpp
/*
首先建图，u 表示 u 在集合中，u+n 表示不在。

跑一遍 Tarjan 缩点……？

骗你的，这个图是 DAG。只能从上面往下面连边。

考虑直接 dp。

设 f(n) 表示 n 去除所有质因子 2 和 3 之后的数字。则对于所有 f 相同的数字分别考虑。显然只有 O(log^2 n) 个。

此时相当于一个数字选了则其右下方的数字一定不能选，换句话说选择的位置单调递减。

直接 dp 即可，时间复杂度 O(n^(1+log_3 2) log^2 n)，虽然但是小常数。
*/
#include <cstdio>
#include <vector>
#include <cassert>

using namespace std;

long long f[25][1024];

int main()
{
	int n;
	scanf("%d", &n);
	long long mul = 1;
	for(int i=1;i<=n;i++)
	{
		if(i%2!=0 && i%3!=0)
		{
			vector<int> vt;
			for(int x=0,px=1;i*px<=n;x++)
			{
				int y = 0, py = 1;
				while(i * px * py <= n)
				{
					y++;
					py *= 3;
				}
				vt.push_back(y);
				px *= 2;
			}
			for(int i=vt.size()-1;i>=0;i--)
			{
				if(i == vt.size()-1)
				{
					assert(vt[i] == 1);
					f[i][0] = 1;
					f[i][1] = 2;
				}
				else
				{
					for(unsigned msk=0;msk<(1<<vt[i]);msk++)
					{
						f[i][msk] = ((msk & (msk >> 1)) ? 0 : f[i+1][(~msk)&((1<<vt[i+1])-1)]);
						// printf("f[%d][%u] = %lld\n", i, msk, f[i][msk]);
					}
					for(int j=0;j<vt[i];j++)
					{
						for(int m=0;m<(1<<(vt[i]-1));m++)
						{
							int xp = (m >> j << (j+1)) | (m & ((1 << j) - 1));
							f[i][xp | (1 << j)] = (f[i][xp | (1 << j)] + f[i][xp]) % 1000000001;
						}
					}
				}
			}
			mul = mul * f[0][(1<<vt[0])-1] % 1000000001;
		}
	}
	printf("%lld\n", mul);
	return 0;
} // rrrrrrrrecall
```
:::
