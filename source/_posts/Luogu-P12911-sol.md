---
title: 题解：P12911 [POI 2020/2021 R2] 棋盘 / Projekt planszy
date: 2026-11-18 22:08:37
updated: 2026-11-18 22:08:37
categories:
  - Solution
tags:
  - Solution
  - Luogu P Problem Solution
---

# 题解：P12911 [POI 2020/2021 R2] 棋盘 / Projekt planszy

看上去毫无思路。我们如果能造出加法和乘法就能上二进制了。

```
..###
...##
#...#
##...
###..
```

诶，若干个 $2\times 2$ 拼起来（按上面的方法）可以实现乘二呢。

那我们可以考虑构造一长串这样的图形，然后连过来！比如二进制下 $10010$ 就可以：

但是你手玩一下发现这样不太行。原因是如果你要连过来：

```
..###
...##
#...#
##...
.....
```

会干扰到上面的小正方形。

那我们考虑加高一点，使用三进制。

```
..###
..###
...##
#..##
#...#
##..#
##...
###..
###..
```

这样就可以连过来了！但是你发现三进制下对应数位为 $2$ 你做不了，还是会干扰到。

考虑四进制。

```
..###
..###
..###
...##
#..##
#..##
#...#
##..#
##..#
##...
###..
###..
###..
```

$1,2$ 都可以直接连过来。对于 $3$，我们可以用这样的东西：

```
..###
..###
..###
...##
#..##
#..##
#...#
##..#
##..#
##...
###..
.....
##...
```

解决。

所以最终行数是 $4\log_4n+O(1)$ 的，列数是 $\log_4n+O(1)$ 的，可以通过。

:::info[rec&code]

[rec](https://www.luogu.com.cn/record/310792763)。

```cpp
#include <stdio.h>
#include <string.h>

char wsx[105][105];

int main()
{
	unsigned long long k;
	scanf("%llu", &k);
	if(k == 0)
	{
		printf("1\n#\n");
		return 0;
	}
	printf("100\n");
	memset(wsx, '#', sizeof wsx);
	for(int i=1;i<=100;i++) wsx[i][1] = '.';
	for(int i=1;i<=33;i++)
	{
		wsx[100-3*i+3][100-i+1] = wsx[100-3*i+2][100-i+1] = wsx[100-3*i+1][100-i+1] = wsx[100-3*i][100-i+1] = wsx[100-3*i+3][100-i] = wsx[100-3*i+2][100-i] = wsx[100-3*i+1][100-i] = wsx[100-3*i][100-i] = '.';
	}
	int cx = 1;
	while(k)
	{
		switch(k & 3)
		{
		case 0: break; // do nothing
		case 1: for(int i=1;i<=100-cx+1;i++) wsx[100-3*cx+3][i] = '.'; break;
		case 2: for(int i=1;i<=100-cx+1;i++) wsx[100-3*cx+2][i] = '.'; break;
		case 3: for(int i=1;i<=100-cx+1;i++) wsx[100-3*cx+2][i] = '.'; wsx[100-3*cx+3][100-cx-1] = '.'; break;
		}
		cx++;
		k >>= 2;
	}
	for(int i=1;i<=100;i++)
	{
		for(int j=1;j<=100;j++)
		{
			putchar(wsx[i][j]);
		}
		putchar('\n');
	}
	return 0;
}
```

:::
