---
title: "之前困扰我的一个较难极限问题的推广 #Rice 积分"
published: 2026-09-14T14:08:00+08:00
description: "利用 Froullani 积分与 Rice 积分，推广一道对数极限问题，并给出一般结果的猜想与数值验证。"
image: ./images/rice-integral/00-cover.png
tags: [数学, 数学分析, 复分析]
category: 数学
lang: "zh-CN"
slug: rice-integral
pinned: false
author: Tear
sourceLink: https://zhuanlan.zhihu.com/p/2055703530330182040
---

不管了，把图放最前面再说

![文章配图 1](./images/rice-integral/01-cover.jpg)

---

前几个月在网络上刷到这样一道题：

$$
\lim_{n\to\infty}\frac{1}{\ln\ln n}\sum_{k=1}^{n}\binom{n}{k}(-1)^k\ln k=\ ?
$$

这也引发了我的进一步猜想...

原题の解法**比较巧妙**，利用了 **Froullani 积分**：

> 假设 $(0,+\infty)$ 上的连续函数 $f(x)$ 在 $0^+$ 和 $+\infty$ 的极限均存在且有限 ，设 $a,b>0$ ，那么在主值意义下，成立：
>
> $$
> \int_0^\infty\frac{f(ax)-f(bx)}{x}\mathrm{d}x=\left[ f(0^+)-f(+\infty) \right]\ln\frac{b}{a}
> $$

> **证明：**
>
> 当 $0<\delta<\Delta<\infty$ 时，
>
> $$
> \begin{align} \int_{\delta}^{\Delta}\frac{f(ax)-f(bx)}{x}\mathrm{d}x&=\int_{\delta}^{\Delta}\frac{f(ax)}{x}\mathrm{d}x-\int_{\delta}^{\Delta}\frac{f(bx)}{x}\mathrm{d}x\\ &=\int_{a\delta}^{a\Delta}\frac{f(x)}{x}\mathrm{d}x-\int_{b\delta}^{b\Delta}\frac{f(x)}{x}\mathrm{d}x\\ &=\int_{a\delta}^{b\delta}\frac{f(x)}{x}\mathrm{d}x-\int_{a\Delta}^{b\Delta}\frac{f(x)}{x}\mathrm{d}x\\ &=f(\xi_{\delta})\int_{a\delta}^{b\delta}\frac{\mathrm{d}x}{x}-f(\eta_{\delta})\int_{a\Delta}^{b\Delta}\frac{\mathrm{d}x}{x} \end{align}
> $$
>
> 令 $\delta\to0^+,\Delta\to+\infty$ ，则 $\xi_{\delta}\to0^+,\xi_{\Delta}\to+\infty$ ，故
>
> $$
> \begin{align} \int_{0}^{\infty}\frac{f(ax)-f(bx)}{x}\mathrm{d}x&=\left[ f(0^+)-f(+\infty) \right]\ln\frac{b}{a}\end{align}
> $$

看到 $f(ax)-f(bx)$ 很容易想到化成积分，但如此一来，积分次序交换的合法性不能保证！

另外用拉马努金主定理在这个假设下证明也是不严谨的， $f$ 能否展开成 $\sum \frac{\varphi(n)}{n!}(-x)^n$ 的形式都不一定（如 $\exp(-1/x)$ ）

---

> 回到题目：
>
> $$
> \displaystyle\lim_{n\to\infty}\frac{1}{\ln\ln n}\sum_{k=1}^{n}\binom{n}{k}(-1)^k\ln k=\ ?
> $$

**Froullani** 告诉我们：

$$
\displaystyle \ln k=\int_{0}^{\infty}\frac{e^{-x}-e^{-kx}}{x}\mathrm{d}x
$$

所以

$$
\begin{align} S_n&=\sum_{k=1}^{n}\binom{n}{k}(-1)^k\ln k\\ &=\sum_{k=1}^{n}\binom{n}{k}(-1)^k\int_{0}^\infty\frac{e^{-x}-e^{-kx}}{x}\mathrm{d}x\\ &=\int_{0}^\infty\frac{1}{x}\sum_{k=1}^{n}\binom{n}{k}(-1)^k(e^{-x}-e^{-kx})\mathrm{d}x\\ &=\int_{0}^\infty\frac{1-e^{-x}-(1-e^{-x})^n}{x}\mathrm{d}x\\ &=-\int_{0}^\infty\left(e^{-x}-ne^{-x}(1-e^{-x})^n\right)\ln x\mathrm{d}x\\ &=\gamma+\underbrace{\int_{0}^\infty ne^{-x}(1-e^{-x})^n\ln x\mathrm{d}x}_{(1-e^{-x})^n\to y}\\ &=\int_{0}^1 n(1-y^{1/n})y\ln\left( -\ln\left( 1-y^{1/n} \right) \right)\frac{1}{n}\frac{y^{1/n-1}}{1-y^{1/n}} \mathrm{d}y+\gamma\\  &=\int_{0}^1 \ln\left( -\ln\left( 1-y^{1/n} \right) \right)y^{1/n} \mathrm{d}y+\gamma\\ &=\int_{0}^1 \ln\left( -\ln\left( -\frac{\ln y}{n}+o\left( \frac{\ln y}{n} \right) \right) \right)(1+o(1)) \mathrm{d}y+\gamma \\ &=\int_{0}^1 \ln\ln n+\ln\left( 1-\frac{\ln (-\ln y)}{\ln n}+o\left( 1 \right) \right)(1+o(1)) \mathrm{d}y+\gamma\\ \end{align}
$$

除以 $\frac{1}{\ln\ln n}$ 不难就有：

$$
\displaystyle\lim_{n\to\infty}\frac{1}{\ln\ln n}\sum_{k=1}^{n}\binom{n}{k}(-1)^k\ln k=1
$$

---

> 做一个推广，我们试着作如下猜想：其中 $s\in\mathbb{Z}_{\geq0}$
>
> $$
> \displaystyle\lim_{n\to\infty}\frac{1}{(\ln\ln n)^s}\sum_{k=1}^{n}\binom{n}{k}(-1)^k(\ln k)^s=\ ?
> $$
>
> 之前**头铁**继续用 Froullani 方法，手搓直到进行不下去了，想了一会感觉这条路是**完全不对**的，
>
> 之后想到用留数表示求和，然后 $0$ 处的**对数奇性产生的贡献**始终提取不了，搁置了一会，
>
> 后来找到了 Rice 积分的估计方法

熟悉『留』的同学们立马可以注意到：（证明留作习题）

$$
\begin{align}\sum_{k=1}^{n}\binom{n}{k}(-1)^k(\ln k)^s&=\frac{1}{2\pi i}\oint_{C}\frac{(-1)^nn!(\ln z)^s}{z(z-1)\cdots(z-n)}\mathrm{d}z\\ \end{align}
$$

我们接着分析：

选取围道如下：（挖去 $0,1,2,\cdots,n$ ）

![文章配图 2](./images/rice-integral/02-contour.jpg)

> 当 $R\to\infty$ 时，大圆弧上的积分 $\to0$ 不说了，大家都知道

> 然后围道内留数给出原来的求和

剩下的就是一个 Hankel 围道，记作 $C_\epsilon$ ，

$0$ 处的小圆弧：[1]

> 取 $\displaystyle \epsilon:=\frac{1}{\ln n}\to0^+(n\to\infty)$
>
> 我们已知 Rice 核的渐进：
>
> $\displaystyle \omega(z)=\frac{(-1)^nn!}{z(z-1)\cdots(z-n)}\sim \frac{n^z}{z}\Gamma(1-z)(n\to\infty)$ ，

$$
\begin{align} \int_{C_\epsilon}\frac{n!(\ln z)^s}{z(z-1)\cdots(z-n)}\mathrm{d}z&\sim \int_{C_\epsilon}\frac{n^z}{z}\Gamma(1-z)(\ln z)^s\mathrm{d}z\\ \end{align}
$$

接着我们做变量替换： $\displaystyle z=\frac{t}{\ln n}$ ，

$$
\begin{align}\int_{C_\epsilon}\frac{n^z}{z}\Gamma\left( 1-z \right)(\ln z)^s\mathrm{d}z&=\int_{C_{t}}\frac{e^t}{t}\Gamma\left( 1-\frac{t}{\ln n} \right)(\ln t-\ln \ln n)^s\mathrm{d}t\\ &=(-\ln \ln n)^s\int_{C_{t}}\frac{e^t}{t}\Gamma\left( 1-\frac{t}{\ln n} \right)\left(1-\frac{\ln t}{\ln \ln n}\right)^s\mathrm{d}t\\ &=(-\ln \ln n)^s\sum_{r\geq 0}\frac{\binom{s}{r}}{(-\ln \ln n)^r}\sum_{m\geq0}\frac{(-1)^m\Gamma^{(m)}\left( 1 \right)}{m!\ln^mn}\int_{C_{t}}e^tt^{m-1}\ln^r t\mathrm{d}t  \end{align}
$$

最后的积分看成求导，利用 Gamma 函数的 Hankel 围道表示， 在这篇文章中有提到：

[相关文章](https://zhuanlan.zhihu.com/p/2020630046742685192)

因此积分可以写为：

$$
-2\pi i\underbrace{\frac{\partial^{r}}{\partial w^r}\frac{1}{\Gamma(-w)}\bigg|_{w=m-1}}_{I_{m,r}}
$$

故

$$
\begin{align}\sum_{k=1}^{n}\binom{n}{k}(-1)^k(\ln k)^s&\sim(-1)^{s+1}(\ln \ln n)^{s}\sum_{m\geq0}\frac{(-1)^m\Gamma^{(m)}\left( 1 \right)}{m!\ln^mn}\sum_{r\geq 0}\frac{\binom{s}{r}I_{m,r}}{(-\ln \ln n)^r}\\  &=(-1)^{s+1}(\ln \ln n)^{s}\left\{ \cdots \right\} \end{align}
$$

这个双层求和展开算起来太繁了，**我最讨厌算来算去的了**，就交给D老师干吧：

$$
\begin{aligned} &1+\frac{s\gamma}{\ln\ln n} +\frac{s(s-1)}{2}\frac{\gamma^2-\pi^2/6}{(\ln\ln n)^2} +\frac{\gamma s}{\ln n\,\ln\ln n} +\frac{\gamma^2 s(s-1)}{\ln n\,(\ln\ln n)^2} \\ &-\frac{s(\gamma^2+\pi^2/6)}{2\ln^2 n\,\ln\ln n} +\frac{s\left(\gamma^3+\frac{\pi^2}{2}\gamma+2\zeta(3)\right)}{3\ln^3 n\,\ln\ln n} +\cdots \end{aligned}
$$

所以我们推广的猜想结果就是：

$$
\displaystyle\lim_{n\to\infty}\frac{1}{(\ln\ln n)^s}\sum_{k=1}^{n}\binom{n}{k}(-1)^k(\ln k)^s=(-1)^{s+1}
$$

> 这个结果有些出乎意料，居然是关于非负整数 $s$ 正负交替的，而且对于充分大的 $n$ 有明显的单调增减趋势

离散点图：[2]

$$
\begin{align} s=1&&s=2\\ s=3&&s=4 \end{align}
$$

![文章配图 3](./images/rice-integral/03-scatter.jpg)

---

当 $s=1$ 时，

$$
\begin{align}\sum_{k=1}^{n}\binom{n}{k}(-1)^k\ln k &\sim\ln \ln n+\gamma+\frac{\gamma}{\ln n}+O\left( \frac{1}{\ln n} \right)\\ \end{align}
$$

下图中近似项展开至 $\ln \ln n+\gamma$ ，展开更多项，拟合得越精确

![s=1,2](./images/rice-integral/04-s1-2.jpg)

*s=1,[2]*

展开至 $\ln \ln n+\gamma+\gamma/\ln n$ ，

![s=1,3](./images/rice-integral/05-s1-3.jpg)

*s=1,[3]*

---

当 $s=2$ 时，

$$
\begin{align}\sum_{k=1}^{n}\binom{n}{k}(-1)^k(\ln k)^2 &\sim-(\ln \ln n)^2-2\gamma\ln\ln n-\gamma^2+\frac{\pi^2}{6}-2\gamma\frac{\ln\ln n}{\ln n}+O\left( \frac{\ln\ln n}{\ln n} \right)\\ \end{align}
$$

下面是展开至第三项的图像：

![s=2,3](./images/rice-integral/06-s2-3.jpg)

*s=2,[3]*

展开至第四项：

![s=2,4](./images/rice-integral/07-s2-4.jpg)

*s=2,[4]*

---

![我能玩鸣潮吗QWQ](./images/rice-integral/08-meme.jpg)

*我能玩鸣潮吗QWQ*

## 参考

1. <https://inria.hal.science/inria-00074439/file/RR-2231.pdf#5#1>
2. <https://imagesplitter.tools/image-collage>
