---
title: "用微分算子法证明 Euler-Maclaurin 求和公式及其推广、若干例子"
published: 2026-04-01T16:42:00+08:00
description: "使用微分算子法证明 Euler-Maclaurin 求和公式，并将求和步长推广至有理数，附几种常用变形与例题。"
image: ./images/euler-maclaurin-operator/00-cover.webp
tags: [数学, 数学分析, 高等数学]
category: 数学
lang: "zh-CN"
slug: euler-maclaurin-operator
pinned: false
author: Tear
sourceLink: https://zhuanlan.zhihu.com/p/2019886289898488811
---

欧拉-麦克劳林求和公式是一个**非常强大的**分析工具！它在**求和的估计**和**误差分析**中扮演着**极其重要**的地位！它在连续与离散之间建立了沟通的桥梁，

另外估阶的方法还有很多，例如：Singularity Analysis（奇点分析技术）、Laplace 方法（鞍点法）、Mellin 逆变换（梅林-佩龙公式）等等，这些笔者以后也会依次写的

欧拉-麦克劳林求和公式使用的**舒适区**就是那些光滑函数在求和端点处导数值**快速衰减或增长可控**，例如： $e^{-x},1/x,\ln x$ ，

像端点处 $e^{n^2},n^n$ 这种**增长爆炸**的欧拉麦克劳林就变得无能了，甚至有时估计出来时发散的，还有就是像 $\sin n^2$ 这种**震荡剧烈**的，也是失效的

---

## Euler-Maclaurin 求和公式

> $\textbf{Theorem:}$
>
> $$
> \begin{align}\sum_{k=a}^{b}f(k)=\int_{a}^{b}f(x)\mathrm{d}x+\frac{f(a)+f(b)}{2}+\sum_{k=1}^{\infty}\frac{B_{2k}}{(2k)!}f^{(2k-1)}(x)\bigg|_{a}^{b} \end{align}\tag{1}
> $$
>
> 其中 $B_{2k}$ 为 $\textbf{Bernoulli numbers}$

**Proof:**

**最常规**的证法就是通过**分部积分**生成伯努利多项式

### 算子法证明

寒假的时候还看到一种证法，是基于**微分算子** $D$ 来实现的：

> 首先我们拥有的是 $\textbf{Bernoulli numbers}$ 的指数生成函数：
>
> $$
> \frac{t}{e^t-1}=\sum_{n=0}^{\infty}\frac{B_{n}}{n!}t^n\tag{2}
> $$

将**微分算子** $D$ 代入（视作**形式级数**），注意到：（将上述展开式两边除以 $t$ ，**展开前两项**，再结合**伯努利数**的性质）

$$
\begin{align} \frac{1}{e^{D}-1}&=\frac{1}{D}-\frac{1}{2}+\sum_{n=1}^{\infty}\frac{B_{2n}}{(2n)!}D^{2n-1} \end{align}\tag{3}
$$

又因为：

$$
\sum_{n=a}^{b-1}e^{nD}=\frac{e^{bD}-e^{aD}}{e^D-1}\tag{4}
$$

结合这两个式子，就有：

$$
\begin{align} \sum_{n=a}^{b-1}e^{nD}&=\left[ D^{-1}-\frac{1}{2}+\sum_{n=1}^{\infty}\frac{B_{2n}}{(2n)!}D^{2n-1} \right](e^{bD}-e^{aD}) \end{align}\tag{5}
$$

两边同时作用于函数 $f(x)$ ：

$$
\begin{align} \sum_{n=a}^{b-1}e^{nD}f(x)&=\left[ D^{-1}-\frac{1}{2}+\sum_{n=1}^{\infty}\frac{B_{2n}}{(2n)!}D^{2n-1} \right](e^{bD}-e^{aD})f(x) \end{align}\tag{6}
$$

> $\textbf{Remark:}$ $D^{-1}$ 相当于**积分**， $e^{\lambda D}$ 相当于**平移算子**（平移 $\lambda$ ）

$$
\begin{align} \sum_{n=a}^{b-1}f(x+n)&=\left[ D^{-1}-\frac{1}{2}+\sum_{n=1}^{\infty}\frac{B_{2n}}{(2n)!}D^{2n-1} \right](f(x+b)-f(x+a))\end{align}\tag{7}
$$

> 令 $x=0$ ：

$\color{red}{\huge!}$ 有一点需要注意：就是 $(D^{-1}f)(x+b)$ 其实是**求不定积分**，是有**积分常数** $C_1$ 的，后面的 $(D^{-1}f)(x+a)$ 也一样，两个积分常数归化为一个常数 $C$ ，但这个 $C$ 也不是任取的。下面就来讲讲这个**关键的问题**！

化简一下，先**暂时**写为：

$$
\begin{align} \sum_{n=a}^{b-1}f(n)&=\int_{a}^{b}f(t)\mathrm{d}t+C+\frac{f(a)-f(b)}{2}+\sum_{n=1}^{\infty}\frac{B_{2n}}{(2n)!}f^{(2n-1)}(t)\bigg|_{a}^{b} \end{align}\tag{8}
$$

此时，两边同时加上 $f(b)$ ，左边就变成从 $a$ 到 $b$ 求和：

$$
\begin{align} \sum_{n=a}^{b}f(n)&=\int_{a}^{b}f(t)\mathrm{d}t+C+\frac{f(a)+f(b)}{2}+\sum_{n=1}^{\infty}\frac{B_{2n}}{(2n)!}f^{(2n-1)}(t)\bigg|_{a}^{b} \end{align}\tag{9}
$$

> 如何求出 $C$ 呢？这是个好问题，考虑令函数 $f(x)=0$ ，就得到 $C=0$

$$
\begin{align} \sum_{n=a}^{b}f(n)&=\int_{a}^{b}f(t)\mathrm{d}t+\frac{f(a)+f(b)}{2}+\sum_{n=1}^{\infty}\frac{B_{2n}}{(2n)!}f^{(2n-1)}(t)\bigg|_{a}^{b} \end{align}\tag{10}
$$

$\mathbb{Q.E.D}$

> 下面我们考虑将最后的级数在 $N$ 处做一个**截断**，即 $\sum_{n=1}^{N}\frac{B_{2n}}{(2n)!}f^{(2n-1)}(t)\bigg|_{a}^{b}+R_{N}$ ，估计余项 $R_{N}$ ：

利用微分中值定理不难得到：

$$
\begin{align} R_N=\frac{B_{2N+2}}{(2N+2)!}f^{(2N+2)}(\xi),\xi\in(a,b) \end{align}\tag{11}
$$

$\textbf{Remark:}$ （**伯努利多项式的一些简单性质**）[1]

> $$
> \begin{align} &\textbf{Definition:}\frac{te^{tx}}{e^t-1}=\sum_{n=0}^{\infty}\frac{B_n(x)}{n!}t^n\\ &1.\frac{\mathrm{d}}{\mathrm{d}x}B_{n+1}(x)=nB_{n}(x)\\ &2.B_n(0)=B_n\\ &3.B_n(x)=-\frac{n!}{(2\pi i)^{n}}\sum_{k\in\mathbb{Z}\setminus\left\{ 0 \right\}}\frac{e^{-2\pi ikx}}{k^{n}}\\ &4.|B_{2n}(\left\{ x \right\})|\leq |B_{2n}|\\ &5.B_n(1-x)=(-1)^nB_n(x) \end{align}
> $$

---

## 推广

### 将求和步长推广至有理数

> 设 $n\in\mathbb{Q}$
>
> $$
> \begin{align}\sum_{k=a}^{b}f\left( \frac{k}{n} \right)=n\int_{a/n}^{b/n}f(x)\mathrm{d}x+\frac{f\left( \frac{a}{n} \right)+f\left( \frac{b}{n} \right)}{2}+\sum_{k=1}^{\infty}\frac{B_{2k}}{(2k)!n^{2k-1}}f^{(2k-1)}(x)\bigg|_{a/n}^{b/n}\end{align}\tag{12}
> $$
>
> 将无穷级数在 $N$ 处**截断**， 余项 $R_N=\frac{B_{2N+2}}{(2N+2)!n^{2N+1}}f^{(2N+2)}(\xi)$ ，
>
> 证明是同理的，用算子法甚至还能推广到实数域

算子法的好处就是不依赖 $n$ 是整数这个条件，它压根不管 $n$ 是个什么成分，只要是个实数就行，而常规的伯努利多项式周期延拓的方法就会有点问题，需要把周期修改成步长，重新进行延拓，就会有点麻烦

从中也可以看出：**算子这种东西的包容性是很强的**

---

### 几种变形

> 另外，还有其他几种**常用的变形**：[2]
>
> $$
> \begin{align} \int_{a}^{b}f(x)\mathrm{d}x=\frac{1}{2}(b-a)(f(a)+f(b))-\sum_{k=1}^{m}\frac{B_{2k}}{(2k)!}(b-a)^{2k}f^{(2k-1)}(x)\bigg|_{a}^{b}-\frac{B_{2m+2}}{(2m+2)!}(b-a)^{2m+2}f^{(2m+2)}(\xi)(b-a),\ \xi\in[a,b] \end{align}\tag{13}
> $$
>
> 将区间 $[a,b]$ 分成 $n$ 等分： $\displaystyle x_i=a+\frac{i}{n}(b-a)$，

$$
\begin{align} \int_{a}^{b}f(x)\mathrm{d}x=\frac{b-a}{2n}\sum_{i=1}^{n}(f(x_{i-1})+f(x_{i}))-\sum_{k=1}^{m}\frac{B_{2k}}{(2k)!}\left( \frac{b-a}{n} \right)^{2k}f^{(2k-1)}(x)\bigg|_{a}^{b}-\frac{B_{2m+2}}{(2m+2)!}\left( \frac{b-a}{n} \right)^{2m+2}\sum_{i=1}^{n}f^{(2m+2)}(\xi_{i})\frac{b-a}{n},\ \xi_{i}\in[x_{i-1},x_{i}] \end{align}\tag{14}
$$

根据导函数的**介值性**，存在 $\eta\in(a,b)$ 使得 $\displaystyle f^{(2m+2)}(\eta)=\frac{1}{n}\sum_{i=1}^{n}f^{(2m+2)}(\xi_{i})$ ，故 $(15)$ 式可改写为：

$$
\begin{align} \int_{a}^{b}f(x)\mathrm{d}x=\frac{b-a}{2n}\sum_{i=1}^{n}(f(x_{i-1})+f(x_{i}))-\sum_{k=1}^{m}\frac{B_{2k}}{(2k)!}\left( \frac{b-a}{n} \right)^{2k}f^{(2k-1)}(x)\bigg|_{a}^{b}-\frac{B_{2m+2}}{(2m+2)!}\left( \frac{b-a}{n} \right)^{2m+2}f^{(2m+2)}(\eta)(b-a),\ \eta\in(a,b) \end{align}\tag{15}
$$

---

## Example 1- 一道CMC真题

> 来自**第九届 CMC 预赛**： 设 $f(x)=\arctan x$ ， $A$ 为常数，若 $\displaystyle B=\lim_{n\to\infty}\left[ \sum_{k=1}^{n}f\left( \frac{k}{n} \right)-An \right]$ 求 $A$ 和 $B$

**Sol:**

在 $\text{E-M}$ 的框架下，就容易了很多：

我们只需使用推广结论 $(35)$ 式，末尾的余项在 $n\to\infty$ 时 $\to0$ ，故

$$
\begin{align}&\sum_{k=1}^{n}f\left( \frac{k}{n} \right)=n\int_{1/n}^{1}f(x)\mathrm{d}x+\frac{f\left( \frac{1}{n} \right)+f\left( 1 \right)}{2}\\ \Leftrightarrow&\sum_{k=1}^{n}f\left( \frac{k}{n} \right)-n\int_{1/n}^{1}f(x)\mathrm{d}x=\frac{f\left( \frac{1}{n} \right)+f\left( 1 \right)}{2}\end{align}
$$

> 所以 $\displaystyle B=\lim_{n\to\infty}\frac{f\left( \frac{1}{n} \right)+f\left( 1 \right)}{2}=\frac{\pi}{8}$

下面计算 $A$ ：

$$
\begin{align}A&=\lim_{n \rightarrow \infty}\int_{1/n}^{1}f(x)\mathrm{d}x\\ &=\int_{0}^{1}f(x)\mathrm{d}x\\ &=\frac{\pi}{4}-\frac{\ln2}{2} \end{align}
$$

其实这方面还有很多例子，详见：

[相关文章](https://zhuanlan.zhihu.com/p/572866894)

---

## Example 2- 精度更高的 Stirling 公式

取 $f(t)=\ln t$ ，就有：

$$
\begin{align}\sum_{k=1}^{n}\ln k=C+\int_{1}^{n}\ln x\mathrm{d}x+\frac{\ln n}{2}+\sum_{k=1}^{\infty}\frac{B_{2k}}{(2k)!}(\ln x)^{(2k-1)}\bigg|_{x=n} \end{align}\tag{16}
$$

即

$$
\begin{align}\ln n!&=C+n\ln n-n+1+\frac{\ln n}{2}+\sum_{k=1}^{\infty}\frac{B_{2k}}{(2k)!}\frac{(2k-2)!}{x^{2k-1}}\bigg|_{x=n}\\ &=C+\ln\left[ \left( \frac{n}{e} \right)^n\sqrt{n} \right]+\sum_{k=1}^{\infty}\frac{B_{2k}}{(2k)(2k-1)}\frac{1}{n^{2k-1}} \end{align}\tag{17}
$$

两边令 $n\to+\infty$ ，根据常规的 **Stirling 公式**， $n!\sim\sqrt{2\pi n}\left( \frac{n}{e} \right)^ne^{\delta_n}$ ，从而 $C=$ $\frac{1}{2}\ln 2\pi$ ，

$$
\begin{align}\delta_n&=\sum_{k=1}^{\infty}\frac{B_{2k}}{(2k)(2k-1)}\frac{1}{n^{2k-1}}\\ &=\frac{1}{12n}+\frac{1}{288n^2}-\frac{139}{51480n^3}-\frac{571}{2488320n^4}+\cdots \end{align}\tag{18}
$$

于是，我们对 **Stirling 公式**进行了更好的改进：

$$
n!\sim\sqrt{2\pi n}\left( \frac{n}{e} \right)^ne^{\frac{1}{12n}+\frac{1}{288n^2}+\mathcal{O}\left( \frac{1}{n^3} \right)}\tag{19}
$$

---

当然欧拉-麦克劳林也不是万能的，像这样的估计，它就做不到了：

$$
\begin{align} \sum_{k=1}^{n}k^n\sim\frac{e}{e-1}n^n \end{align}
$$

失败的原因就是 $x^{n+1}$ 在 $n$ 处的值增长太陡峭，公式右端甚至不收敛

---

还有一些内容：

[相关回答](https://www.zhihu.com/question/1999579438535426838/answer/1999866025844442431)

## 参考

1. <https://zhuanlan.zhihu.com/p/376527005>
2. 梅加强《数学分析》P261-263
