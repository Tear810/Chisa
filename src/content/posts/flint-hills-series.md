---
title: "从Flint-Hills series的敛散性出发——无理测度的奇妙旅程#无理测度"
published: 2025-04-08T22:42:00+08:00
description: "从 Flint-Hills 级数的敛散性出发，介绍 n 阶有理逼近、Liouville 定理、Roth 定理、零测集定理与无理测度，并回到 Flint-Hills 级数的收敛性分析。"
image: ./images/flint-hills-series/00-cover.webp
tags: [数论, 初等数论, 数学分析]
category: 数学
lang: "zh-CN"
slug: flint-hills-series
pinned: false
author: Tear
sourceLink: https://zhuanlan.zhihu.com/p/32736456040
---

最近，笔者受到这个视频[1][2]的启发，故撰此文.

现在就让我们开始这段**奇妙的旅程**吧！

（本文的过程会比较**耐心详细**，若有表述不当的地方还请指出，因为笔者也是第一次学习这方面的知识~）

> 码字不易，赠人玫瑰，手留余香~

---

> 咳咳，这次没有回响了

---

> 之所以将 **Flint-Hills series** 作为此次旅途的引入，是为了**更自然**地说明**无理测度的意义**：

![Flint-Hills series](./images/flint-hills-series/01-flint-hills-series.png)

关于这个级数的**敛散性**问题，涉及到 $\pi$ 的**无理度**，目前也是个**悬而未决**的问题.[3]

> 把这个级数偷偷放进高数习题里面，说不定一个晚上能出一个当代高斯~

## 引入——初探 Flint-Hills 级数

首先，我们先观察一下每一项的情况：

记 $a_n=\frac{1}{n^3\sin^2(n)}$ ，那么如果说**Flint-Hills series**是收敛的，那么至少 $\left\{ a_n \right\}$ 的极限应该是趋近于 $0$ 的，

$$
\begin{align}&a_{1}=\frac{1}{1^3\sin^2(1)}\approx 1.4122...\\ &a_{2}=\frac{1}{2^3\sin^2(2)}\approx 0.151...\\ &a_{3}=\frac{1}{3^3\sin^2(3)}\approx 1.8598...\\ &a_{4}=\frac{1}{4^3\sin^2(4)}\approx 0.02728...\\ &a_{5}=\frac{1}{5^3\sin^2(5)}\approx 8.7\times 10^{-3}\\ \end{align}
$$

**似乎**一切都在向 $0$ 走去...，**可是**，

当你取 $n=355$ 时，**它却** $a_{355}=\frac{1}{355^3\sin^2(355)}\approx 24.598...$ 我们很容易发现这是由于 $\sin(355)$ **过于接近** $0$ **了**，甚至 $355^3$ 都没能把它**捞上来**！

换句话说，也就是 $355$ 过于接近$\pi$ **的某个整数倍**了，经过验算， $355\approx 113\pi$

> 由此可见 $\pi$ 可以被**有理近似**为 $\frac{355}{113}$ .

当然了，像 $a_{355}$ 这样的**奇异值**一定还有很多，它们的下标 $n$ 一定满足$n\approx q\pi\left( q\in N \right)$

，即 $\pi\approx \frac{n}{q}$

> 而由于这些**奇异值**的存在，导致**Flint-Hills series**的敛散性**被它们主导**

因此这个**级数的敛散性**与 $\pi$ 的**有理逼近**产生了关联

由此，便引出了**无理测度**的相关概念..........

---

## 何为无理测度？

为了衡量一个无理数***有多无理***，数学家们提出来**无理测度（irrationality measure）**的概念.

在介绍无理测度的概念之前，我们先给出几个相关的定理（一切为了铺垫~）：

### n 阶有理逼近的定义

> 若**无理数** $\alpha$ 存在 $n$ 阶逼近，则存在**无穷多个不同的**有理数 $\dfrac{p}{q}$ 满足： $\left| \alpha-\frac{p}{q} \right|<\frac{C}{q^n}$ 其中 $C$ 为一个只依赖于 $\alpha$ 的常数，而逼近的阶数表达的是一种**渐进行为**

---

### 刘维尔（Liouville）定理

> 这个定理是说：一个 $n$ 次代数数**不存在**高于 $n$ 阶的有理逼近.
>
> **该定理等价于**：若 $\alpha$ 是一个$n$ 次代数数，则对任意的 $\epsilon>0,C>0$ 满足不等式
>
> $$
> \begin{align}\left| \frac{p}{q}-\alpha \right|<\frac{C}{q^{n+\epsilon}} \end{align}
> $$
>
> 的整数解 $(p,q)$ 的个数**有限**.

**Proof:**

我们先做一下**准备工作**：

设 $n$ 次整系数多项式 $f(x)$ ，它的一个根为 $n$ 次代数数 $\alpha$： $f(x)=a_nx^n+a_{n-1}x^{n-1}+\cdot\cdot\cdot+a_1x+a_0$，其中 $a_i\in \mathbb{N}$

将 $\alpha$ 代入，得到

$$
f(\alpha)=a_n\alpha^n+a_{n-1}\alpha^{n-1}+\cdot\cdot\cdot+a_1\alpha+a_0=0\tag{1}
$$

我们假设一个有理数 $\dfrac{p}{q}$ **足够接近** $\alpha$ ，

则有 $f\left( \frac{p}{q} \right)\ne0$

即

$$
\begin{align}f\left( \frac{p}{q} \right)&=a_n\left( \frac{p}{q} \right)^n+a_{n-1}\left( \frac{p}{q} \right)^{n-1}+\cdot\cdot\cdot+a_1\left( \frac{p}{q} \right)+a_0\\ &=\frac{a_np^n+a_{n-1}p^{n-1}q+\cdot\cdot\cdot+a_1pq^{n-1}+a_0q^n}{q^n}\ne 0 \end{align}
$$

由于 $p,q,a_i\in \mathbb{N}$ ，那么就有了：$\left| a_np^n+a_{n-1}p^{n-1}q+\cdot\cdot\cdot+a_1pq^{n-1}+a_0q^n \right|\in \mathbb{N^*}$ 因而，

$$
\begin{align}\left| f\left( \frac{p}{q} \right) \right|&=\frac{\left| a_np^n+a_{n-1}p^{n-1}q+\cdot\cdot\cdot+a_1pq^{n-1}+a_0q^n \right|}{q^n}\geq \frac{1}{q^n} \end{align}
$$

然后我们利用 $(1)$ 式，得到：

$$
\begin{align}\left| f\left( \frac{p}{q} \right)-f(\alpha) \right|&\geq \frac{1}{q^n} \end{align}
$$

回顾有理逼近的定义， 我们的式子里应该要有**一个代数数**和**一个有理数**，而不是含 $f()$ 的

此时，聪明的你一定能想到使用**Lagrange中值定理**来处理：

在 $\left[ \alpha,\frac{p}{q} \right]$ 上存在实数 $\xi$ ，使得

$$
\begin{align}\left| f'(\xi) \right|\left| \frac{p}{q}-\alpha \right|&\geq \frac{1}{q^n} \end{align}
$$

由于 $f'(x)$ 为多项式，所以 $f'(x)$ 在$\left[ \alpha,\frac{p}{q} \right]$ 上有界，

故存在 $M$ ，使得 $\left| f'(\xi) \right|<M$

所以存在 $M$ ，使得以下不等式成立：

$$
\begin{align}\color{red}{M\left| \frac{p}{q}-\alpha \right|}>\left| f'(\xi) \right|\left| \frac{p}{q}-\alpha \right|&\geq \color{red}{\frac{1}{q^n}} \end{align}
$$

整理一下，

$$
\begin{align}\left| \frac{p}{q}-\alpha \right|>\frac{1}{Mq^n} \end{align}\tag{2}
$$

现在我们的**准备工作**做完了，开始使用**反证法**来证明刘维尔定理：

**假设**存在**无穷多个不同的**有理数 $\dfrac{p}{q}$ 满足：（其中 $\epsilon$ 为一个**不为零的正数**）（即**假设**$\alpha$ 存在高于 $n$ 阶有理逼近）

$$
\begin{align}\left| \frac{p}{q}-\alpha \right|<\frac{C}{q^{n+\epsilon}} \end{align}
$$

> 可以发现这是 $\alpha$ 的 $n+\epsilon$ 阶**有理逼近的定义**

由于存在充分大的 $q$ ，使得

$$
\begin{align}\frac{C}{q^{\epsilon}}<\frac{1}{M} \end{align}
$$

即

$$
\begin{align}\left| \frac{p}{q}-\alpha \right|<\frac{1}{Mq^{n}} \end{align}
$$

这就与 $(2)$ 式相矛盾，故假设不成立

> 而 $(2)$ 式代表的是$\alpha$ 的 $n$ 阶**有理逼近**

> 所以我们得到结论：1.一个 $n$ 次代数数**不存在**高于 $n$ 阶的有理逼近.
>
> 2.若 $\alpha$ 是一个$n$ 次代数数，那么对任意的 $\epsilon>0,C>0$ 满足不等式
>
> $$
> \begin{align}\left| \frac{p}{q}-\alpha \right|<\frac{C}{q^{n+\epsilon}} \end{align}
> $$
>
> 的整数解 $(p,q)$ 的个数**有限**

$$
\mathbb{Q.E.D}
$$

---

### Roth 定理

> 若 $\alpha$ 是一个**无理代数数**，那么对任意的 $\epsilon>0$ 满足不等式
>
> $$
> \begin{align}\left| \alpha-\frac{p}{q} \right|<\frac{1}{q^{2+\epsilon}} \end{align}
> $$
>
> 的整数解 $(p,q)$ 的个数**有限**
>
> 其等价于：**无理代数数**的有理逼近的阶**不超过** $2$

$\text {Roth}$ 定理的**证明较为复杂**，**证明技巧较高**，限于笔者**水平有限**，

若想知道证明的过程，请跳转目录“参考书籍”，参见**华罗庚的《数论导引》P533-P548**

---

### 零测集定理

> 该定理简述为：所有存在高于 $2$ 阶有理逼近的数所组成的集合是零测度集
>
> 用**数学语言**描述如下：
>
> $$
> \begin{align}A=\left\{ \alpha \in \mathbb{R}|\alpha存在高于 2阶有理逼近 \right\}\\  \end{align}
> $$
>
> $m(A)=0$ 其中 $m$ 代表**集合的测度**

**Proof:**

考虑 $\alpha$ 的 $2+\epsilon$ 阶逼近，则：

$$
\begin{align}\left| \alpha -\frac{p}{q} \right|<\frac{C}{q^{2+\epsilon}} \end{align}
$$

当 $q$ **足够大**时，有 $q^{2+\epsilon}>C$ ，此时 $C$ 可以只考虑等于 $1$ 的情况：

$$
\begin{align}\left| \alpha -\frac{p}{q} \right|<\frac{1}{q^{2+\epsilon}} \end{align}\tag{I}
$$

> 我们将在 $\left[ 0,1 \right]$ 上证明这个定理，通过平移区间，即可证明任意 $\left[ n,n+1 \right]$ 上的零测集定理.

由 $(\text I)$ 式容易知道： $\alpha$ 在 $\dfrac{p}{q}$ 的一个**邻域**中：$\displaystyle U_{p,q,\epsilon}=\left[ \frac{p}{q}-\frac{1}{q^{2+\epsilon}},\frac{p}{q}+\frac{1}{q^{2+\epsilon}} \right]$ .

即

$$
\begin{align}\alpha\in\bigcup_{0<\frac{p}{q}<1}U_{p,q,\epsilon} \end{align}
$$

任取 $N\in \mathbb{Z}^+$ ,则依然有：

$$
\begin{align}\alpha\in\bigcup_{0<\frac{p}{q}<1,q\geq N}U_{p,q,\epsilon} \end{align}
$$

这里**借用**一下视频中的图片，便于读者理解：

![文章配图 2](./images/flint-hills-series/02-cover-intervals.jpg)

$\ast$ 我们记 $A_{\epsilon}=\left\{ \alpha\in\mathbb{R}|\alpha存在大于等于 2+\epsilon\  阶有理逼近 \right\}$ ，所以 $\alpha$ 满足 $(\text I)$ 式.

然后可以得到 $\displaystyle A_{\epsilon}\subset \bigcup_{0<\frac{p}{q}<1,q\geq N}U_{p,q,\epsilon}$

接下来先估计一下这个集合的**测度上界**：

对于**单独的**区间 $U_{p,q,\epsilon}$ ，有：

$$
\begin{align}m\left( U_{p,q,\epsilon} \right)\end{align}=\frac{2}{q^{2+\epsilon}}
$$

由**图片**可知：如果**固定** $q$ ，区间 $U_{p,q,\epsilon}$ 中至多有 $(q-1)$ 个小区间，因此，

$$
\begin{align}m\left( \bigcup_{0<\frac{p}{q}<1,q固定}U_{p,q,\epsilon} \right)\leq \left( q-1 \right)\frac{2}{q^{2+\epsilon}}<\frac{2}{q^{1+\epsilon}} \end{align}
$$

而整个并集的测度必然 $\leq$ 各个 $q$ 对应的并集测度之和：

$$
\begin{align}m\left( \bigcup_{0<\frac{p}{q}<1,q\geq N}U_{p,q,\epsilon} \right)\leq \sum_{q=N}^{\infty}m\left( \bigcup_{0<\frac{p}{q}<1,q固定}U_{p,q,\epsilon} \right) \end{align}
$$

结合以上两个不等式，得到：

$$
\begin{align}m\left( \bigcup_{0<\frac{p}{q}<1,q\geq N}U_{p,q,\epsilon} \right)\leq \sum_{q=N}^{\infty}\frac{2}{q^{1+\epsilon}} \end{align}
$$

$$
\begin{align}\Rightarrow m\left( A_{\epsilon} \right)< \sum_{q=N}^{\infty}\frac{2}{q^{1+\epsilon}} \end{align}
$$

我们用**定积分**来对右边级数进行放缩：（从函数图像上明显得到这个不等关系）

$$
\begin{align}\Rightarrow m\left( A_{\epsilon} \right)< \sum_{q=N}^{\infty}\frac{2}{q^{1+\epsilon}}<\int_{N-1}^{\infty}\frac{2}{x^{1+\epsilon}}\mathrm{d}x=\frac{2}{\epsilon\left( N-1 \right)^{\epsilon}}\\ \end{align}
$$

由于 $N$ 的任意性，可以令 $N\rightarrow+\infty$ ，则

$$
\begin{align}m\left( A_{\epsilon} \right)<\lim_{N \rightarrow +\infty}\frac{2}{\epsilon\left( N-1 \right)^{\epsilon}}\rightarrow 0 \end{align}\tag{II}
$$

所以 $A_{\epsilon}$ 的测度只能是 $0$ ，即 $A_{\epsilon}$ **是零测度集**

考虑到

$$
\begin{align}A=\bigcup_{\epsilon>0} A_{\epsilon} \end{align}
$$

则 $A$ 也是零测度集.

$$
\mathbb{Q.E.D}
$$

---

## 终于等到你——无理测度

> 定义如下：
>
> $$
> \begin{align}\mu(\alpha)=\sup_{\mu_0\in\mathbb{R}^{+}}\left[ 0<\left| \alpha-\frac{p}{q} \right|<\frac{1}{q^{\mu_0}}存在无穷多个不同的有理数解 \right] \end{align}
> $$

细心的读者已经发现：**无理测度**其实就是 $\alpha$ **有理逼近阶数的上确界**

而有理逼近表达的是逼近行为，很多情况下常数 $C$ 是不重要的，因此定义中 $C$ 取了 $1$ .

> 或定义为：
>
> $$
> \begin{align}\mu(\alpha)=\inf_{\mu_0\in\mathbb{R}^{+}}\left[ 0<\left| \alpha-\frac{p}{q} \right|<\frac{1}{q^{\mu_0}}存在有限个不同的有理数解 \right] \end{align}
> $$

[4]

> 根据 $\text{Roth}$ 定理，**任何**无理代数数的无理测度都是 $2$
>
> 而**有理数**的无理测度为 $1$
>
> 若无理测度 $\mu(\alpha)$ 越大，说明 $\alpha$ 可以被更好地被有理数逼近， $\alpha$ 的无理性越大

但需要**注意**的是：虽然**无理代数数**的无理测度都是 $2$ ，但是对于**超越数**来说，它们的无理测度大于等于 $2$ .

> 注：自然对数的底数 $e$ 的无理测度是 $2$ （为啥？╮(╯▽╰)╭）.

![留一张图，供读者体会.](./images/flint-hills-series/03-reader.jpg)

---

### Corollary 1

> 一个无理数的无理测度和它**倒数**的无理测度相同

这个命题从**直觉**上是**绝对正确**的，让我们来证明它叭！

**Proof:**

$$
\begin{align}\left| \frac{1}{\alpha}-\frac{q}{p} \right|&=\left| \frac{q}{\alpha p} \right|\left| \alpha-\frac{p}{q} \right|\\ &<\left| \frac{q}{\alpha p} \right|\frac{1}{q^{\mu_0}}\\ &=\frac{\left| \frac{p}{q} \right|^{\mu_0-1}}{\left| \alpha \right|p^{\mu_0}}\\ &<\frac{\left( \left| \alpha \right|+1 \right)^{\mu_0-1}}{\left| \alpha \right|p^{\mu_0}}=\frac{C}{p^{\mu_0}}\\ \end{align}
$$

$$
\mathbb{Q.E.D}
$$

有了这个推论，我们有： $\displaystyle \mu(\pi)=\mu\left( \frac{1}{\pi} \right)$ ，所以我们可以通过研究 $\dfrac{1}{\pi}$ 的无理测度来得到 $\pi$ 的无理测度.

---

## 回归——深入 **Flint-Hills** 级数

现在，我们回归到“引入”部分的 **Flint-Hills** 级数，我们将讨论**这类级数**的**敛散性**：

$$
\begin{align}\sum_{n=1}^{\infty}\frac{1}{n^3\sin^2(n)} \end{align}
$$

我们先研究一下 $\dfrac{1}{\pi}$ 的无理测度，这对我们接下来的讨论是很有帮助的：

> 首先有以下不等式成立：（证明略去）
>
> $$
> \begin{align}\frac{2}{\pi}\left| x \right|<\left| \sin x \right|<\left| x \right|\left( \left| x \right|<\frac{\pi}{2} \right) \end{align}
> $$

假设为 $n$ 为离 $m\pi$ **最近的整数** ，放在数轴上我们可以清晰地知道 $\displaystyle \left| n-m\pi \right|\leq\frac{\pi}{2}$ ：

![.](./images/flint-hills-series/04-number-line.png)

利用不等式技巧可知：

$$
\begin{align}\left| \sin(n) \right|=\left| \sin(n-m\pi) \right|\geq\frac{2}{\pi}\left| n-m\pi \right|=2n\left| \frac{1}{\pi}-\frac{m}{n} \right| \end{align}\tag{3}
$$

可以发现：不等式右端长得很像无理测度

我们将 **Flint-Hills** 级数进行一个推广，记

$$
\begin{align}A_n=\frac{1}{n^u\sin^v(n)} \end{align}
$$

利用 $(3)$ 式可知，

$$
\begin{align}A_n=\frac{1}{n^u\sin^v(n)}&\leq \frac{1}{n^u\left( 2n \right)^v\color{red}{\left| \frac{1}{\pi}-\frac{m}{n} \right|}^v}\\  \end{align}\tag{4}
$$

**红色部分**我们可以将其与无理测度相联系起来：

假设 $\pi$ 的无理测度为 $\mu$ ，取一个**任意小的正数** $\epsilon$ ，那么$\pi$ 不存在 $\mu+\epsilon$ 阶有理逼近

要记得 **Corollary 1**告诉我们的东西： $\displaystyle \mu(\pi)=\mu\left( \frac{1}{\pi} \right)$

，也就是有这个不等式成立：

$$
\begin{align}\left| \frac{1}{\pi}-\frac{m}{n} \right|>\frac{1}{n^{\mu+\epsilon}} \end{align}
$$

将这个不等式用到 $(4)$ 里面：

$$
\begin{align}A_n=\frac{1}{n^u\sin^v(n)}&\leq \frac{1}{n^u\left( 2n \right)^v\color{red}{\left| \frac{1}{\pi}-\frac{m}{n} \right|}^v}\\ &<\frac{1}{n^u\left( 2n \right)^vn^{-v(\mu+\epsilon)}}\\&=\mathcal{O}\left( \frac{1}{n^{-\mu v-\epsilon v+v+u}} \right) \end{align}\tag{5}
$$

下面我们接着**慢慢分析**：

---

**若**想让序列 $A_n$ 的极限趋近于 $0$ ，那么有：

$$
\begin{align}-\mu v-\epsilon v+v+u>0 \end{align}\tag{6}
$$

有一点需要注意：我们取的 $\epsilon$ 可以任意小，因此只需要：

$$
\begin{align}&-\mu v+v+u>0\\ \Leftrightarrow&\mu(\pi)\equiv \mu<1+\frac{u}{v} \end{align}\tag{7}
$$

也就是说：如果 $\displaystyle \lim_{n \rightarrow \infty}A_n=0$ ，那么$\pi$ 的无理测度**小于** $1+\frac{u}{v}$

---

如果 $\pi$ 的无理测度**大于** $1+\frac{u}{v}$ ，那么意味着**存在无穷多个不同的有理数** $\frac{p}{q}$ 满足这个不等式：

$$
\begin{align}\left| \frac{1}{\pi}-\frac{p}{q} \right|\leq \frac{1}{q^{1+\frac{u}{v}}} \end{align}\tag{8}
$$

那么就有以下不等式成立：

$$
\begin{align}\left| \sin q \right|&=\left| \sin (q-p\pi) \right|\\ &\leq\left| q-p\pi \right|=q\pi\left| \frac{1}{\pi}-\frac{p}{q} \right|\leq \frac{\pi}{q^{\frac{u}{v}}} \end{align}\tag{9}
$$

由此推出：

$$
\begin{align}A_q=\frac{1}{q^u\left| \sin q \right|^v}\geq \frac{1}{q^u\left( \frac{\pi}{q^{u/v}} \right)^{v}}=\frac{1}{\pi^v}>0 \end{align}\tag{10}
$$

所以如果 $\displaystyle \lim_{n \rightarrow \infty}A_n$ 发散，那么$\pi$ 的无理测度**大于** $1+\frac{u}{v}$

> 但是 $1+\frac{u}{v}$ 处于**临界值**时（即 $\mu(\pi)=1+\frac{u}{v}$ ），我们**无法判断** $\displaystyle \lim_{n \rightarrow \infty}A_n$ 的敛散性.
>
> 但**遗憾**的是，目前对于 $\mu(\pi)$ 估计的**最好结果**是 $\mu(\pi)\leq 7.103205334137...$ ，因此我们连 $\displaystyle \lim_{n \rightarrow \infty}A_n$ 是否收敛都未知...

---

回顾前文我们得到的 $(5)$ 式，那么易知：

如果不等式

$$
\begin{align}-\mu v-\epsilon v+v+u>1 \end{align}
$$

成立，则 $\sum_{n=1}^{\infty}A_n$ 收敛

由于我们取的 $\epsilon$ 可以任意小，那么只需：

$$
\begin{align}-\mu v+v+u>1 \end{align}
$$

，

变形得到

$$
\begin{align}&\mu(\pi)\equiv \mu<1+\frac{u-1}{v} \end{align}\tag{11}
$$

> 总结一下：对于下面这个级数的敛散性，
>
> $$
> \begin{align}\sum_{n=1}^{\infty}\frac{1}{n^u\sin^v(n)} \end{align}
> $$
>
> 有：
>
> 若 $\mu(\pi)<1+\frac{u-1}{v}$ ，则**收敛**
>
> 若 $\mu(\pi)<1+\frac{u-1}{v}$ ，则**发散**

将 $u=3,v=2$ 代入，得到 $\mu(\pi)<1+\frac{u-1}{v}=2$

但是 $\pi$ 的无理测度必然**不低于** $2$ ，于是上述结论对于判别 **Flint-Hills** 级数的敛散性**存在局限**.

以上结果是2011年的这篇论文[5]的结果，

而2022年的这篇论文[6]，论文的作者对这个问题进行了**更深入的讨论**，并且指出通过研究 $\pi$ 的无理测度**可能无法解决**这一问题.

> 欲知后事如何，且听下回分解......

---

## 参考书籍

1.《数论导引》（华罗庚著）

链接: <https://pan.baidu.com/s/1taBGDeuILmuzCwZ1xDjgHA?pwd=3141>

> **提取码: 3141**

2.《数论导引(第5版)》-[英]G·H·哈代

链接: <https://pan.baidu.com/s/1osAlwr4y3Ku7py7JxWzsiA?pwd=5926>

> **提取码: 5926**

---

## 参考

1. <https://b23.tv/hFKmQwe>
2. <https://www.bilibili.com/video/BV1V7QmYtEq9/?spm_id_from=333.1387.homepage.video_card.click&vd_source=8c01f10f8c7bc49f069723d34b8d8e71>
3. <https://arxiv.org/pdf/1104.5100>
4. <https://mathworld.wolfram.com/IrrationalityMeasure.html>
5. <https://arxiv.org/pdf/1104.5100>
6. <https://arxiv.org/pdf/2208.13356>
