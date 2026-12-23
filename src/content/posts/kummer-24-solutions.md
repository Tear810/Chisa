---
title: "超几何方程——Kummer 的24个解与背后的群结构"
published: 2026-08-01T10:51:00+08:00
description: "从 Frobenius 定理与超几何方程的三个正则奇点出发，梳理 Kummer 的 24 个解及其背后的群结构。"
image: ./images/kummer-24-solutions/00-cover.png
tags: [数学, 特殊函数, 微分方程]
category: 数学
lang: "zh-CN"
slug: kummer-24-solutions
pinned: false
author: Tear
sourceLink: https://zhuanlan.zhihu.com/p/2054975517049222930
---

大家在高中认识超几何函数的时候，我们都知道它起源于超几何方程 $z(1-z)y''+[c-(a+b+1)z]y'-aby=0$ ，该方程在 $z=0,1,\infty$ 有正则奇点

没有歧义的情况下，以下将 ${}_2F_1$ 简记为 $F$

本来是想写 Mellin 变换的，然后想到了 Mellin-Barnes 积分，又想到了超几何相关的东西，然后就是当中最根本的东西：超几何方程的解...

我们不禁要问：为什么会有这么多解？为什么是24个？24有什么特殊之处吗？**难道 Kummer 在致敬牢大？？？**

---

## 前置：Frobenius 定理

> 对于一个二阶线性常微分方程： $y''  (z)+p(z)y  '  (z)+q(z)y(z)=0$
>
> 如果 $p,q$ 在 $z_0$ 处解析，那么解就是普通的泰勒级数 $\sum a_n(z-z_0)^n$
>
> 如果 $z_0$ 是 $p$ 或 $q$ 的极点，但不超过一阶，那么 $z_0$ 是正则奇点，此时解的形式为： $(z-z_0)^\rho\sum a_n(z-z_0)^n$ ，其中 $\rho$ 称为特征指数
>
> 特征指数由指标方程确定，可将上述级数代回方程，将相同次数的 $z$ 合并起来，令常数项为 $0$ ，会得到一个关于 $\rho$ 的二次方程： $\rho(\rho-1)+p_0\rho+q_0=0$ ，其中 $p_0=\lim_{z\to z_0}zp(z)$ ， $q_0=\lim_{z\to z_0}z^2q(z)$

[相关文章](https://zhuanlan.zhihu.com/p/444426474)

---

## Step 1：三个奇点处的局部解

### z=0 处

此时特征指数为 $0,1-c$ ，

> 以 $\rho=1-c$ 为例，

此时解具有结构： $\displaystyle y_2(z)=z^{1-c}\sum_{n=0}^{\infty}a_nz^n$

代回原方程，我们将得到 $a_n$ 的递推：

$$
\frac{a_n}{a_{n-1}}=\frac{(a-c+n)(b-c+n)}{n(1-c+n)}
$$

所以 $a_n=\frac{(a-c+1)_n(b-c+1)_n}{n!(1-c+1)_n}$

最终得到 $y_2(z)=z^{1-c}F(a-c+1,b-c+1;2-c;z)$

另一个指数 $\rho=0$ 同理

综上，局部基本解为：

$$
\begin{align} y_1(z)&=F(a,b;c;z)\\ y_2(z)&=z^{1-c}F(a-c+1,b-c+1;2-c;z) \end{align}
$$

### z=1 处

作换元 $z\to1-z$ ，将正则奇点转化成 $0$ ，方程变为：

$$
z(1-z)y''+[(a+b-c+1)-(a+b+1)z]y'-aby=0
$$

此时计算得特征指数为 $0,c-a-b$

事实上也就把上一种情况里的 $a,b,c$ 换了一下，此时可以“借用”上一种情况的结论：

得到此情况的局部基本解如下：

$$
\begin{align} y_1(z)&=F(a,b;a+b-c+1;1-z)\\ y_2(z)&=(1-z)^{c-a-b}F(c-a,c-b;c-a-b+1;1-z) \end{align}
$$

### z=∞ 处

作换元 $z\to z^{-1}$ ，同样把正则奇点转化成 $0$ ，方程变为：

$$
z^2(z-1)y''+z[(a+b-1)+(2-c)z]y'-aby=0
$$

此时计算得特征指数为 $a,b$

分别把 $y_5(z)=z^a\sum a_nz^n,y_6(z)=z^b\sum b_nz^n$ 代入方程，

得到系数的递推关系：

$$
\displaystyle \frac{a_n}{a_{n-1}}=\frac{(a+n-1)(a-c+n)}{n(a-b+n)}
$$

$$
\displaystyle \frac{b_n}{b_{n-1}}=\frac{(b+n-1)(b-c+n)}{n(b-a+n)}
$$

所以 $\displaystyle a_n=\frac{(a)_n(a-c+1)_n}{n!(a-b+1)_n},b_n=\frac{(b)_n(b-c+1)_n}{n!(b-a+1)_n}$

得到此情况的局部基本解如下：

$$
\begin{align} y_5(z)&=z^{-a}F(a,a-c+1;a-b+1;z^{-1})\\ y_6(z)&=z^{-b}F(b,b-c+1;b-a+1;z^{-1}) \end{align}
$$

三个正则奇点，六个解，任意两个解构成一组基，张成二维解空间

---

## Step 2：超几何方程正则奇点在分式线性变换下的置换

经过 $\text{Euler}$ 、 $\text{Pfaff}$ 三种变换；加上原先的，一个超几何函数可以有四种形式：

$$
\begin{align}F(a,b;c;z) & \xrightarrow{\text{Euler 变换}}  (1-z)^{c-a-b}F(c-a,c-b;c;z) \\ &\xrightarrow{\text{Pfaff 变换1}} (1-z)^{-a}F\left(a,c-b;c;\frac{z}{z-1}\right) \\ &\xrightarrow{\text{Pfaff 变换2}} (1-z)^{-b} F\left(c-a,b;c;\frac{z}{z-1}\right)\end{align}
$$

再根据三个奇点处的局部解（共 $6$ 个），组合起来，于是总共有 $4\times6=24$ 个解，如下表所示：

![文章配图 1](./images/kummer-24-solutions/01-kummer-table.jpg)

这 $24$ 个究竟有什么特殊之处呢？

我们知道，超几何方程有三个正则奇点 $\{0,1,\infty\}$

然后注意到保持奇点 $\{0,1,\infty\}$ 不变的**分式线性变换**共有 $6$ 个：

| 变换 | 对参数(a,b,c)的作用 | 奇点的置换 |
| --- | --- | --- |
| z | (a,b,c) | (1)(0)(∞) |
| 1-z | (a,b,a+b-c+1) | (∞)(0,1) |
| 1/z | (a,a-c+1,a-b+1) | (1)(0,∞) |
| 1/(1-z) | (a,a-b+1,a-c+1) | (1,∞,0) |
| z/(z-1) | (a,c-b,a-b+1) | (0)(1,∞) |
| (z-1)/z | (b,c-a,b-a+1) | (0,∞,1) |

三个元素至多有 $6$ 置换，因此上述变换包含了全部，所以说这 $24$ 个解的特殊之处就在于包含了所有分式线性变换

---

## Step 3：背后的群结构

以下参考：

[The finite group of the Kummer solutions](https://www.tandfonline.com/doi/full/10.1080/10652460410001672997)

我们引入八面体旋转对称群 $O$ ，对八面体的每个面进行标记：

![文章配图 2](./images/kummer-24-solutions/02-octahedron.jpg)

事实上， $O$ 是 $S_6$ 的子群，且生成元为 $g_1=(2,4,5,3),g_2=(1,2,6,5)$ ，

群元素与超几何方程的解的对应关系如下表所示：

![文章配图 3](./images/kummer-24-solutions/03-group-table.jpg)

我们现在来说明这是怎么对应的：

设 $x_i(i=1,2,\cdots6)$ 为 $6$ 个变量，且满足 $\sum_{i=1}^{6}x_i=0$ ，考虑如下函数：

$$
f(x)=F\left( \frac{1}{2}x_1+x_2+x_3,\frac{1}{2}x_1+x_2+x_4;1+x_1-x_6;-\frac{x_1+x_6}{x_3+x_4} \right)
$$

并定义上面的四个变量为 $(a,b;c;z)$ ，所以 $f=F(a,b;c;z)$

我们将群元素 $g\in O$ 作用于 $f$ 的 $6$ 个变量，

> 我们用 $g_1=(2,4,5,3)$ 作用一下试试：

$$
f(g_1(x))=F\left( \frac{1}{2}x_1+x_4+x_3,\frac{1}{2}x_1+x_4+x_5;1+x_1-x_6;-\frac{x_1+x_6}{x_2+x_5} \right)
$$

此时不难发现，换成 $(a,b;c;z)$ 的“语言”就是：

$$
f(g_1(x))=F\left(b,c-a;c;\frac{z}{z-1}\right)
$$

> 同理，将 $g_2=(1,2,6,5)$ 作用上去：

$$
f(g_2(x))=F(1+a-c,1+b-c;1+a+b-c;1-z)
$$

> 注：上面保持 $1$ 和 $6$ 不变的置换组组成了 $O$ 的子群（一个阶为 $4$ 的循环群），描述了通过 $\text{Euler}$ 变换连接的四个解

但上述得到解只含有超几何函数，前面的 $z,(1-z)$ 的幂次因子却没有，为了完整地添上这些因子，论文中构造了如下函数：

$$
\begin{align}C(x)=&(-1)^{(x_1-x_6)/4+(1/12)}(x_1+x_6)^{(x_1-x_6)/2+(1/6)}\\ &\times(x_2+x_5)^{(x_2-x_5)/2+(1/6)}(-x_3-x_4)^{(x_1-x_6)/2+(x_2-x_5)/2+(1/3)} \end{align}
$$

同理，我们也可以将 $O$ 中的元素作用到函数 $C$ 上，如下所示：

$$
g:f(x)\to \frac{C(gx)}{C(x)}f(gx)
$$

容易验证这刚好对应了 $\text{Kummer}$ 的 $24$ 个解，但事实上，其中多乘了一个 $(-1)^{\alpha_i}$ 因子， $\alpha_i$ 在表格中已经给出

如果我们引入八面体完全对称群 $O_h$ （也就是在 $O$ 的基础上加入了面与面之间的反射对称）

那么在 $O$ 的基础上又多了个生成元 $g_3=(3,4)$ ，将 $g_3$ 作用于函数 $f$ 不难发现就是交换了 $a,b$ 的位置

因此，若是基于 $O_h$ ，那么会得到 $48$ 个解，即：将每一个函数的 $a,b$ 交换一下

---

我们知道：超几何方程只是 $\text{Riemman}$ 方程的特例：

$$
\text{Riemman Equation:}\\ u^{\prime \prime}(z)+\left(\frac{1-\alpha-\alpha^{\prime}}{z-z_{a}}+\frac{1-\beta-\beta^{\prime}}{z-z_{b}}+\frac{1-\gamma-\gamma^{\prime}}{z-z_{c}}\right) u^{\prime}(z) \\ +\left(\frac{\alpha \alpha^{\prime}\left(z_{a}-z_{b}\right)\left(z_{a}-z_{c}\right)}{z-z_{a}}+\frac{\beta \beta^{\prime}\left(z_{b}-z_{c}\right)\left(z_{b}-z_{a}\right)}{z-z_{b}}+\frac{\gamma \gamma^{\prime}\left(z_{c}-z_{a}\right)\left(z_{c}-z_{b}\right)}{z-z_{c}}\right) \\ \times \frac{u(z)}{\left(z-z_{a}\right)\left(z-z_{b}\right)\left(z-z_{c}\right)}=0
$$

其中的参数满足： $\alpha+\alpha'+\beta+\beta'+\gamma+\gamma'=1$

当

$$
\displaystyle(z_a,z_b,z_c)=(0,\infty,1),\begin{cases}(\alpha,\alpha')=(0,1-c)\\ (\beta,\beta')=(a,b)\\ (\gamma,\gamma')=(0,c-a-b) \end{cases}
$$

时，退化为超几何方程

引用 $\text{Riemman}$ 的记号，我们可以用 $P$ 符号表示它的解：

$$
P=\begin{Bmatrix} z_a&z_b&z_c&\\ \alpha&\beta&\gamma&z\\ \alpha'&\beta'&\gamma'& \end{Bmatrix}
$$

仿照超几何方程，我们也可以得到 $\text{Riemman}$ 方程的 $24$ 个解、 $48$ 个解，这里不再赘述

---
