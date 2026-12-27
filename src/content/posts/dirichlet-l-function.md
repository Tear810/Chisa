---
title: "Dirichlet L 函数"
published: 2026-12-27T16:33:00+08:00
description: "解析延拓的三种证明与结构注记"
image: ""
tags: [数学, 数论, 复分析]
category: 数学
lang: "zh-CN"
slug: dirichlet-l-function
pinned: false
author: Tear
---

> 部分求和与特征正交性 · Hurwitz zeta 函数 · Mellin 变换与 theta 级数

## 1 Introduction

Dirichlet $L$-函数是解析数论的核心对象之一，其定义源于狄利克雷对算术级数中素数分布的研究。然而，定义该函数的狄利克雷级数仅在一个半平面上绝对收敛，这一局限性使得许多深刻性质——如函数方程、特殊值公式以及素数定理的精确误差项——无法在原始定义域内得到完整表述。解析延拓正是突破这一局限的关键步骤：它将函数从收敛半平面推广为整个复平面上的亚纯函数（或整函数），从而为研究其全局性质提供了合法舞台。

从历史与逻辑的双重角度看，Dirichlet $L$-函数的解析延拓可以沿三条主要路线展开。

- **第一条路线（部分求和 + 特征正交性）**：对于非主特征，部分和 $\sum_{n\le N}\chi(n)$ 的一致有界性使得级数在 $\Re(s)>0$ 上收敛并解析，从而将自然边界从 $\Re(s)>1$ 推进至 $\Re(s)>0$。主特征的情形则通过其与黎曼 zeta 函数的显式关系 $L(s,\chi_0)=\zeta(s)\prod_{p\mid q}(1-p^{-s})$ 获得延拓，唯一的极点位于 $s=1$。
- **第二条路线（Hurwitz zeta）**：利用 Hurwitz zeta 函数的 Euler–Maclaurin 展开，将 $L(s,\chi)$ 表示为有限个 Hurwitz zeta 值的线性组合，从而继承后者到整个复平面的亚纯延拓。
- **第三条路线（Mellin 变换 + theta 级数）**：也是现代处理中最具结构感的方法——通过 Mellin 变换将 $L$-函数与 theta 型级数联系起来。对于原特征 $\chi$，theta 级数 $\theta_\chi(t)=\sum_{n\in\mathbb{Z}}\chi(n)n^\delta e^{-\pi n^2t/q}$ 满足模变换下的函数方程，对其 Mellin 变换并拆分积分区间，即可同时得到 $L$-函数的解析延拓与函数方程。

三条路线的共同结论是：对于模 $q$ 的原特征 $\chi$，$L(s,\chi)$ 可亚纯延拓至整个复平面；若 $\chi$ 非主，则延拓为整函数；若 $\chi$ 为主，则仅在 $s=1$ 处有单极点，留数为 $\prod_{p\mid q}(1-p^{-1})$。完成延拓后的 $L$-函数满足函数方程

$$
\Lambda(s,\chi)=\varepsilon_\chi\Lambda(1-s,\overline{\chi}),
$$

其中 $\Lambda(s,\chi)=(q/\pi)^{(s+\delta)/2}\Gamma((s+\delta)/2)L(s,\chi)$，$\delta$ 由 $\chi(-1)$ 决定。

本文的后续安排如下：第二节回顾狄利克雷特征的基本性质与 $L$-函数的初始定义；第三节分别详述上述三条延拓路径，并比较其适用条件与论证代价；第四节讨论延拓后 $L$-函数在 $s=1$ 处的行为及其算术含义；第五节简要说明函数方程的推导与对称性结构；最后以解析延拓在素数定理证明中的角色作结，并指出从 Dirichlet $L$-函数到一般自守 $L$-函数的结构性推广方向。

## 2 Dirichlet 特征的定义

### 2.1 Dirichlet 特征

> **定义 2.1　Dirichlet 特征**
>
> 设 $q$ 为正整数。一个函数 $\chi:\mathbb{Z}\to\mathbb{C}$ 称为模 $q$ 的 **Dirichlet 特征**（或简称模 $q$ 特征），如果它满足以下条件：
>
> 1. **完全积性**：对任意 $m,n\in\mathbb{Z}$，有
>    $$\chi(mn)=\chi(m)\chi(n);$$
> 2. **周期性**：对任意 $n\in\mathbb{Z}$，有
>    $$\chi(n+q)=\chi(n);$$
> 3. **非零性**：$\chi(1)\ne0$（等价地，$\chi(1)=1$）。

由完全积性和 $\chi(1)\ne0$ 可知 $\chi(1)=1$。事实上，

$$
\chi(1)=\chi(1\cdot1)=\chi(1)^2,
$$

而 $\chi(1)\ne0$，故 $\chi(1)=1$。

> **注 2.1　模 $q$ 的乘法幺半群**
>
> 由周期性，$\chi$ 可视为定义在 $\mathbb{Z}/q\mathbb{Z}$ 上的函数。条件 (1) 与 (3) 表明 $\chi$ 在乘法幺半群 $(\mathbb{Z}/q\mathbb{Z},\cdot)$ 上是完全积性的。

> **定义 2.2　主特征**
>
> 模 $q$ 的主特征（principal character）$\chi_0$ 定义为
>
> $$
> \chi_0(n)=
> \begin{cases}
> 1, & \gcd(n,q)=1,\\
> 0, & \gcd(n,q)>1.
> \end{cases}
> $$

> **定义 2.3　导子与原始特征**
>
> 设 $\chi$ 为模 $q$ 的 Dirichlet 特征。若存在 $q$ 的正因子 $d<q$ 以及模 $d$ 的特征 $\chi^*$，使得对任意 $n\in\mathbb{Z}$ 有
>
> $$
> \chi(n)=\chi^*(n)\qquad(\text{当 }\gcd(n,q)=1\text{ 时}),
> $$
>
> 则称 $\chi$ 是 **非原始的**（imprimitive），并称 $\chi$ 由 $\chi^*$ 诱导。若不存在这样的真因子 $d$，则称 $\chi$ 为 **原始的**（primitive）。所有诱导 $\chi$ 的模中最小的那个模称为 $\chi$ 的 **导子**（conductor），记作 $f(\chi)$。

## 3 基本性质

> **命题 3.1　特征值的性质**
>
> 设 $\chi$ 为模 $q$ 的 Dirichlet 特征，则对任意 $n\in\mathbb{Z}$：
>
> 1. 若 $\gcd(n,q)>1$，则 $\chi(n)=0$；
> 2. 若 $\gcd(n,q)=1$，则 $\chi(n)$ 是单位根，且 $\chi(n)^{\varphi(q)}=1$，其中 $\varphi$ 为 Euler 函数。

**证明.**

(1) 若 $\gcd(n,q)=d>1$，则存在素数 $p\mid d$，从而 $p\mid n$ 且 $p\mid q$。由周期性可找到 $m$ 使得 $m\equiv n\pmod q$ 且 $\gcd(m,q)>1$ 中含某素数 $p$ 恰一次。记 $m=pm'$，$\gcd(pm',q)$ 中 $p$ 的指数为 1。由周期性 $\chi(m)=\chi(n)$。另一方面取 $m''=m'+q$，则 $\gcd(m'',q)=1$ 且 $pm''\equiv pm'\pmod{pq}$，故 $\chi(pm'')=\chi(pm')$。由完全积性 $\chi(p)\chi(m'')=\chi(p)\chi(m')$，而 $\chi(m'')\ne0$（若 $\gcd(m'',q)=1$，需先证单位上非零）。由 $\chi(m'')$ 可逆（单位根）得 $\chi(p)=0$，从而 $\chi(n)=0$。

(2) 若 $\gcd(n,q)=1$，由 Euler 定理 $n^{\varphi(q)}\equiv1\pmod q$，故由周期性和完全积性

$$
\chi(n)^{\varphi(q)}=\chi(n^{\varphi(q)})=\chi(1)=1.
$$

因此 $\chi(n)$ 是 $\varphi(q)$ 次单位根。 $\blacksquare$

> **命题 3.2　正交性**
>
> 设 $q$ 为正整数，$\widehat{G}$ 表示模 $q$ 的 Dirichlet 特征全体，其中 $G=(\mathbb{Z}/q\mathbb{Z})^\times$。则：
>
> 1. 对任意模 $q$ 特征 $\chi$，
>    $$
>    \sum_{n=1}^q\chi(n)=
>    \begin{cases}
>    \varphi(q), & \chi=\chi_0,\\
>    0, & \chi\ne\chi_0.
>    \end{cases}
>    $$
> 2. 对任意 $a\in\mathbb{Z}$ 且 $\gcd(a,q)=1$，
>    $$
>    \sum_{\chi}\chi(a)=
>    \begin{cases}
>    \varphi(q), & a\equiv1\pmod q,\\
>    0, & a\not\equiv1\pmod q,
>    \end{cases}
>    $$
>    其中求和遍历模 $q$ 的所有特征。
> 3. 对任意 $m,n\in\mathbb{Z}$，
>    $$
>    \sum_{\chi}\chi(m)\overline{\chi(n)}=
>    \begin{cases}
>    \varphi(q), & m\equiv n\pmod q,\ \gcd(mn,q)=1,\\
>    0, & \text{否则}.
>    \end{cases}
>    $$

**证明.**

(1) 若 $\chi=\chi_0$，则 $\chi_0(n)=1$ 当且仅当 $\gcd(n,q)=1$，故 $\sum_{n=1}^q\chi_0(n)=\varphi(q)$。若 $\chi\ne\chi_0$，则存在 $a$ 使 $\gcd(a,q)=1$ 且 $\chi(a)\ne1$。由周期性

$$
\sum_{n=1}^q\chi(n)=\sum_{n=1}^q\chi(an)=\chi(a)\sum_{n=1}^q\chi(n),
$$

故 $(1-\chi(a))\sum\chi(n)=0$，从而 $\sum\chi(n)=0$。

(2) 这是有限 Abel 群 $G$ 上特征标的正交关系，可由 (1) 对商群 $G/\langle a\rangle$ 应用得到，或直接由特征标理论。

(3) 由 (2) 及 $\chi(m)\overline{\chi(n)}=\chi(mn^{-1})$（当 $n$ 可逆时）即得。 $\blacksquare$

> **命题 3.3　特征群的结构**
>
> 模 $q$ 的 Dirichlet 特征全体在逐点乘法下构成一个有限 Abel 群，记作 $\widehat{(\mathbb{Z}/q\mathbb{Z})^\times}$，其阶为 $\varphi(q)$，且同构于 $(\mathbb{Z}/q\mathbb{Z})^\times$ 的 Pontryagin 对偶群。特别地，
>
> $$
> \widehat{(\mathbb{Z}/q\mathbb{Z})^\times}\cong(\mathbb{Z}/q\mathbb{Z})^\times.
> $$

> **命题 3.4　$L$ 级数的 Euler 乘积**
>
> 设 $\chi$ 为模 $q$ 的 Dirichlet 特征，定义 Dirichlet $L$ 函数
>
> $$
> L(s,\chi)=\sum_{n=1}^{\infty}\frac{\chi(n)}{n^s},\qquad \Re(s)>1.
> $$
>
> 则当 $\Re(s)>1$ 时绝对收敛，且有 Euler 乘积
>
> $$
> L(s,\chi)=\prod_p\left(1-\frac{\chi(p)}{p^s}\right)^{-1},
> $$
>
> 其中乘积遍历所有素数 $p$。

> **定理 3.1　Dirichlet 定理**
>
> 设 $a,q$ 为互素的正整数，则算术级数 $a+kq$（$k=0,1,2,\ldots$）中含有无穷多个素数。

> **注 3.1　证明关键**
>
> Dirichlet 定理的证明依赖于非主特征的 $L(s,\chi)$ 在 $s=1$ 处非零这一事实，而后者又依赖于特征的正交性。

> **定义 3.1　诱导特征**
>
> 设 $q$ 为正整数，$d\mid q$，且 $\chi^*$ 为模 $d$ 的 Dirichlet 特征。定义模 $q$ 的函数 $\chi$ 如下：
>
> $$
> \chi(n)=
> \begin{cases}
> \chi^*(n), & \gcd(n,q)=1,\\
> 0, & \gcd(n,q)>1.
> \end{cases}
> $$
>
> 则 $\chi$ 是模 $q$ 的 Dirichlet 特征，称为由 $\chi^*$ 诱导的模 $q$ 特征。此时也称 $\chi^*$ 是 $\chi$ 的一个诱导特征。

> **定义 3.2　原始特征**
>
> 设 $\chi$ 为模 $q$ 的 Dirichlet 特征。若不存在 $q$ 的真因子 $d<q$ 以及模 $d$ 的 Dirichlet 特征 $\chi^*$，使得 $\chi$ 由 $\chi^*$ 诱导，则称 $\chi$ 为**原始 Dirichlet 特征**，简称**原特征**（primitive character）。
>
> 等价地，$\chi$ 是模 $q$ 的原始特征，当且仅当不存在 $q$ 的真因子 $d<q$ 以及模 $d$ 的特征 $\chi^*$，使得对任意满足 $\gcd(n,q)=1$ 的整数 $n$，都有
>
> $$
> \chi(n)=\chi^*(n).
> $$

> **定义 3.3　导子**
>
> 设 $\chi$ 为模 $q$ 的 Dirichlet 特征。所有能够诱导 $\chi$ 的模 $d$ 特征中，最小的正整数 $d$ 称为 $\chi$ 的**导子**（conductor），记作 $f(\chi)$。于是 $\chi$ 是原始特征当且仅当
>
> $$
> f(\chi)=q.
> $$

> **注 3.2　主特征的导子**
>
> 主特征 $\chi_0$ 模 $q$ 的导子为 $1$；当 $q>1$ 时，主特征不是原始特征。

## 4 Dirichlet L 函数及其解析延拓

设 $q$ 为正整数，$\chi$ 为模 $q$ 的 Dirichlet 特征。其 $L$ 函数为

$$
L(s,\chi)=\sum_{n=1}^{\infty}\frac{\chi(n)}{n^s},\qquad \Re(s)>1.
$$

由 $|\chi(n)|\le1$ 知级数在 $\Re(s)>1$ 绝对收敛，故在该半平面定义全纯函数。我们证明：

> **定理 4.1　解析延拓**
>
> 设 $\chi$ 为模 $q$ 的 Dirichlet 特征。
>
> 1. 若 $\chi=\chi_0$ 为主特征，则 $L(s,\chi_0)$ 可亚纯延拓到 $\mathbb{C}$，在 $s=1$ 有简单极点，留数为 $\varphi(q)/q$，其余点全纯。
> 2. 若 $\chi\ne\chi_0$，则 $L(s,\chi)$ 可全纯延拓到整个复平面 $\mathbb{C}$。

全文约定：$\chi(0)=\chi(q)=0$（因 $q>1$ 且特征在非单位处为零）；$M_\chi(x)=\sum_{1\le n\le x}\chi(n)$；$\varphi$ 为 Euler 函数；$\tau(\chi)=\sum_{m=0}^{q-1}\chi(m)e^{2\pi im/q}$ 为 Gauss 和；$(s)_k=s(s+1)\cdots(s+k-1)$，$(s)_0=1$。

## 5 预备知识

> **引理 5.1　特征正交性**
>
> 设 $\chi$ 为模 $q$ 的非主特征。则对任意整数 $a\ge0$，
>
> $$
> \sum_{n=a+1}^{a+q}\chi(n)=0.
> $$
>
> 特别地，对任意 $x\ge0$，
>
> $$
> |M_\chi(x)|\le q-1.
> $$

**证明.** 先证长度为 $q$ 的区间和为 $0$。由周期性只需证 $S:=\sum_{n=1}^q\chi(n)=0$。因 $\chi$ 非主，它在单位群 $(\mathbb{Z}/q\mathbb{Z})^\times$ 上非平凡，故存在 $a$ 与 $q$ 互素使 $\chi(a)\ne1$。映射 $n\mapsto an\bmod q$ 是 $\{1,\ldots,q\}$ 的置换（因 $(a,q)=1$）。并且对每个 $n$，

$$
\chi(an)=\chi(a)\chi(n).
$$

事实上：若 $(n,q)=1$，则 $(an,q)=1$，由完全积性得 $\chi(an)=\chi(a)\chi(n)$；若 $(n,q)>1$，则 $(an,q)>1$，两边均为 $0$。于是

$$
S=\sum_{n=1}^q\chi(an)=\chi(a)\sum_{n=1}^q\chi(n)=\chi(a)S.
$$

由 $\chi(a)\ne1$ 得 $(1-\chi(a))S=0$，故 $S=0$。由周期性，任意长度 $q$ 的区间和也为 $0$。

再证部分和有界。写 $x=kq+r$，$k\in\mathbb{Z}_{\ge0}$，$0\le r<q$。则

$$
M_\chi(x)=\sum_{j=0}^{k-1}\sum_{n=jq+1}^{(j+1)q}\chi(n)+\sum_{n=kq+1}^{kq+r}\chi(n).
$$

第一个和由上面结论为 $0$；第二个和至多 $r\le q-1$ 项，每项模 $\le1$，故 $|M_\chi(x)|\le q-1$。 $\blacksquare$

> **引理 5.2　Abel 变换 / 部分求和**
>
> 设 $a_n$ 为数列，$A(t)=\sum_{n\le t}a_n$（$A(0)=0$），$f$ 为连续可微函数。则对 $X\ge1$，
>
> $$
> \sum_{n\le X}a_nf(n)=A(X)f(X)-\int_1^X A(t)f'(t)\,\mathrm{d}t.
> $$

**证明.** 先证离散版本：对整数 $N\ge1$，

$$
\sum_{n=1}^N a_nf(n)=A(N)f(N)-\sum_{n=1}^{N-1}A(n)\bigl(f(n+1)-f(n)\bigr).
$$

由 $a_n=A(n)-A(n-1)$，

$$
\begin{aligned}
\sum_{n=1}^N a_nf(n)
&=\sum_{n=1}^N\bigl(A(n)-A(n-1)\bigr)f(n)\\
&=\sum_{n=1}^N A(n)f(n)-\sum_{n=0}^{N-1}A(n)f(n+1).
\end{aligned}
$$

第二式中 $A(0)=0$，故

$$
\begin{aligned}
\sum_{n=1}^N a_nf(n)
&=\sum_{n=1}^N A(n)f(n)-\sum_{n=1}^{N-1}A(n)f(n+1)\\
&=A(N)f(N)+\sum_{n=1}^{N-1}A(n)\bigl(f(n)-f(n+1)\bigr),
\end{aligned}
$$

即得离散版本。对 $f$ 在 $[n,n+1]$ 上用 Newton–Leibniz 公式，$f(n+1)-f(n)=\int_n^{n+1}f'(t)\,\mathrm{d}t$，且 $A(n)=A(t)$ 对 $t\in[n,n+1)$，故

$$
\sum_{n=1}^{N-1}A(n)\bigl(f(n+1)-f(n)\bigr)=\int_1^N A(t)f'(t)\,\mathrm{d}t.
$$

代入离散版本并令 $N\to X$（$X$ 整数时取 $N=X$；一般 $X$ 取 $N=\lfloor X\rfloor$ 并注意 $f$ 在 $[N,X]$ 上的贡献趋于 $0$，或直接用 Stieltjes 分部积分）即得连续版本。 $\blacksquare$

> **引理 5.3　Gauss 和的基本性质**
>
> 设 $\chi$ 为模 $q$ 的原始特征，$\tau(\chi)=\sum_{m=0}^{q-1}\chi(m)e^{2\pi im/q}$。则
>
> 1. $|\tau(\chi)|^2=q$；
> 2. 对任意整数 $\xi$，
>    $$
>    G(\chi,\xi):=\sum_{m=0}^{q-1}\chi(m)e^{2\pi im\xi/q}=
>    \begin{cases}
>    \overline{\chi(\xi)}\,\tau(\chi), & (\xi,q)=1,\\
>    0, & (\xi,q)>1.
>    \end{cases}
>    $$

**证明.** (1) 先设 $(\xi,q)=1$。令 $n=\xi m\bmod q$，则 $m=\xi^{-1}n\bmod q$，且 $\chi(m)=\chi(\xi^{-1})\chi(n)=\overline{\chi(\xi)}\chi(n)$。于是

$$
G(\chi,\xi)=\sum_{n=0}^{q-1}\overline{\chi(\xi)}\chi(n)e^{2\pi in/q}=\overline{\chi(\xi)}\,\tau(\chi).
$$

下面证 $(\xi,q)>1$ 时 $G(\chi,\xi)=0$。设 $d=(\xi,q)>1$，$q'=q/d<q$。则 $e^{2\pi i\xi n/q}=e^{2\pi i(\xi/d)n/q'}$ 只依赖 $n\bmod q'$。按 $n=n_0+kq'$（$n_0\bmod q'$，$k=0,\ldots,d-1$）分组：

$$
G(\chi,\xi)=\sum_{n_0\bmod q'}e^{2\pi i(\xi/d)n_0/q'}\sum_{k=0}^{d-1}\chi(n_0+kq').
$$

若 $G(\chi,\xi)\ne0$，则存在某个 $n_0$ 使内层和 $C(n_0):=\sum_{k=0}^{d-1}\chi(n_0+kq')\ne0$。由此可构造模 $q'$ 的特征 $\chi'$ 使 $\chi(n)=\chi'(n)$ 对 $(n,q)=1$ 成立，与 $\chi$ 原始矛盾。故 $G(\chi,\xi)=0$。

(2) 用 Parseval 恒等式。对 $a\bmod q$，由离散 Fourier 变换的 Parseval：

$$
\sum_{a=0}^{q-1}|G(\chi,a)|^2=q\sum_{m=0}^{q-1}|\chi(m)|^2=q\varphi(q).
$$

另一方面，由 (1) 中已证部分，对 $(a,q)=1$ 有 $|G(\chi,a)|^2=|\tau(\chi)|^2$，对 $(a,q)>1$ 有 $G(\chi,a)=0$。故

$$
\sum_{a=0}^{q-1}|G(\chi,a)|^2=\varphi(q)|\tau(\chi)|^2.
$$

比较两式得 $\varphi(q)|\tau(\chi)|^2=q\varphi(q)$，即 $|\tau(\chi)|^2=q$。 $\blacksquare$

> **注 5.1　非原始情形**
>
> 若 $\chi$ 非原始，则 $|\tau(\chi)|$ 一般不等于 $\sqrt{q}$，且 $G(\chi,\xi)$ 在非单位处的消失性质可能失效。这正是证明三要求 $\chi$ 原始的原因。

## 6 证明一：部分求和与特征正交性

本证明将收敛域从 $\Re(s)>1$ 推进到 $\Re(s)>0$，并说明结合函数方程可到全平面。

**定理 4 (2) 的证明（$\Re(s)>0$ 部分）.** 设 $\chi\ne\chi_0$。对 $X>1$，在引理 5 中取 $a_n=\chi(n)$，$f(t)=t^{-s}$，则 $A(t)=M_\chi(t)$，$f'(t)=-st^{-s-1}$，故

$$
\sum_{n\le X}\frac{\chi(n)}{n^s}=\frac{M_\chi(X)}{X^s}+s\int_1^X\frac{M_\chi(t)}{t^{s+1}}\,\mathrm{d}t.
$$

现令 $X\to\infty$，设 $\sigma=\Re(s)>0$。

- 由引理 5，$|M_\chi(X)|\le q-1$，而 $|X^{-s}|=X^{-\sigma}\to0$，故
  $$\frac{M_\chi(X)}{X^s}\to0.$$
- 被积函数满足
  $$\left|\frac{M_\chi(t)}{t^{s+1}}\right|\le\frac{q-1}{t^{\sigma+1}},$$
  且 $\int_1^\infty t^{-\sigma-1}\,\mathrm{d}t=1/\sigma<\infty$（因 $\sigma>0$），故积分 $\int_1^\infty M_\chi(t)t^{-s-1}\,\mathrm{d}t$ 绝对收敛。

因此

$$
L(s,\chi)=s\int_1^\infty\frac{M_\chi(t)}{t^{s+1}}\,\mathrm{d}t,\qquad \Re(s)>0.
$$

右端积分在 $\Re(s)>0$ 的任意紧子集 $K$ 上一致收敛：取 $\sigma_0=\min_{s\in K}\Re(s)>0$，则被积函数模 $\le(q-1)t^{-\sigma_0-1}$，而 $\int_1^\infty t^{-\sigma_0-1}\,\mathrm{d}t<\infty$。被积函数关于 $s$ 全纯，由 Weierstrass 定理，右端定义 $\Re(s)>0$ 上的全纯函数。它与 $\Re(s)>1$ 上的 $L(s,\chi)$ 一致，故给出了 $L(s,\chi)$ 到 $\Re(s)>0$ 的全纯延拓。 $\blacksquare$

> **注 6.1　如何到全平面**
>
> 本方法自然给出 $\Re(s)>0$。要延拓到全平面，可用证明三中的函数方程
>
> $$
> \Lambda(s,\chi)=W(\chi)\Lambda(1-s,\overline{\chi}),\qquad
> \Lambda(s,\chi)=\left(\frac{q}{\pi}\right)^{(s+\delta)/2}\Gamma\left(\frac{s+\delta}{2}\right)L(s,\chi),
> $$
>
> 其中 $\delta\in\{0,1\}$ 为 $\chi$ 的奇偶性，$|W(\chi)|=1$。函数方程表明 $L(s,\chi)$ 由 $L(1-s,\overline{\chi})$ 决定：当 $\Re(s)\le0$ 时 $\Re(1-s)\ge1$，而 $L(1-s,\overline{\chi})$ 已由绝对收敛的级数定义。两个表达式在带形 $0<\Re(s)<1$ 上重叠且一致，故可延拓到全平面。$\Gamma$ 因子的极点处 $L$ 取零以保持 $\Lambda$ 全纯（见证明三末）。

## 7 证明二：Hurwitz zeta 函数

本证明将 $L(s,\chi)$ 写成 Hurwitz zeta 函数的有限线性组合，利用后者的亚纯延拓直接得到 $L(s,\chi)$ 到 $\mathbb{C}$ 的延拓。

### 7.1 Hurwitz zeta 函数的解析延拓

> **定义 7.1　Hurwitz zeta 函数**
>
> 设 $a>0$。对 $\Re(s)>1$，
>
> $$
> \zeta(s,a)=\sum_{n=0}^{\infty}\frac{1}{(n+a)^s}.
> $$

> **定理 7.1　Hurwitz zeta 的延拓**
>
> $\zeta(s,a)$ 可亚纯延拓到 $\mathbb{C}$，唯一极点为 $s=1$，为简单极点，留数为 $1$；其余点全纯。

**证明.** 用带余项的 Euler–Maclaurin 求和公式。对 $f\in C^{2m}[0,N]$，

$$
\sum_{n=0}^N f(n)=\int_0^N f(x)\,\mathrm{d}x+\frac{f(0)+f(N)}{2}+\sum_{k=1}^m\frac{B_{2k}}{(2k)!}\bigl(f^{(2k-1)}(N)-f^{(2k-1)}(0)\bigr)+R_m,
$$

其中 $B_{2k}$ 为 Bernoulli 数，余项

$$
R_m=-\int_0^N\frac{B_{2m}(\{x\})}{(2m)!}f^{(2m)}(x)\,\mathrm{d}x,
$$

$B_{2m}(\{x\})$ 为周期 Bernoulli 多项式，$\{x\}$ 为小数部分；$B_{2m}(\{x\})$ 有界，记 $|B_{2m}(\{x\})|\le M_{2m}$。

取 $f(x)=(x+a)^{-s}$。逐次求导得

$$
f^{(k)}(x)=(-1)^k(s)_k(x+a)^{-s-k},\qquad (s)_k=s(s+1)\cdots(s+k-1).
$$

特别地，

$$
f^{(2k-1)}(0)=(-1)^{2k-1}(s)_{2k-1}a^{-s-2k+1}=-(s)_{2k-1}a^{-s-2k+1}.
$$

又

$$
\int_0^N(x+a)^{-s}\,\mathrm{d}x=\left[\frac{(x+a)^{1-s}}{1-s}\right]_{x=0}^{x=N}=\frac{(N+a)^{1-s}-a^{1-s}}{1-s}.
$$

现设 $\Re(s)>1-2m$，令 $N\to\infty$。则：

- $(N+a)^{1-s}\to0$；
- $f^{(2k-1)}(N)=(-1)^{2k-1}(s)_{2k-1}(N+a)^{-s-2k+1}\to0$，对 $k\le m$ 成立；
- 余项积分
  $$R_m(s,a):=-\int_0^\infty\frac{B_{2m}(\{x\})}{(2m)!}(s)_{2m}(x+a)^{-s-2m}\,\mathrm{d}x$$
  绝对收敛：被积函数模 $\le\frac{M_{2m}}{(2m)!}|(s)_{2m}|(x+a)^{-\Re(s)-2m}$，而 $\int_0^\infty(x+a)^{-\Re(s)-2m}\,\mathrm{d}x$ 收敛当 $\Re(s)+2m>1$，即 $\Re(s)>1-2m$。且该积分在 $\Re(s)>1-2m$ 的紧集上一致收敛，故 $R_m(s,a)$ 在该半平面全纯。

综合得，对 $\Re(s)>1-2m$，

$$
\zeta(s,a)=\frac{a^{s-1}}{s-1}+\frac{a^{-s}}{2}+\sum_{k=1}^m\frac{B_{2k}}{(2k)!}(s)_{2k-1}a^{-s-2k+1}+R_m(s,a).
$$

右端第一项 $\frac{a^{s-1}}{s-1}$ 是 $s$ 的亚纯函数，唯一极点为 $s=1$，简单，留数 $1$；第二项、求和项及 $R_m$ 均全纯。故该式给出 $\zeta(s,a)$ 到 $\Re(s)>1-2m$ 的亚纯延拓，唯一极点为 $s=1$，留数 $1$。由 $m$ 任意，延拓到 $\mathbb{C}$。 $\blacksquare$

### 7.2 L 函数的 Hurwitz 表示与极点分析

> **命题 7.1　Hurwitz 表示**
>
> 设 $\chi$ 为模 $q$ 的特征。则对 $\Re(s)>1$，
>
> $$
> L(s,\chi)=q^{-s}\sum_{r=1}^q\chi(r)\zeta\left(s,\frac{r}{q}\right).
> $$

**证明.** 按 $n\equiv r\pmod q$ 分组，$r=1,\ldots,q$。写 $n=r+kq$，$k\ge0$，则

$$
L(s,\chi)=\sum_{r=1}^q\chi(r)\sum_{k=0}^\infty\frac{1}{(r+kq)^s}
=\sum_{r=1}^q\chi(r)q^{-s}\sum_{k=0}^\infty\frac{1}{(k+r/q)^s}
=q^{-s}\sum_{r=1}^q\chi(r)\zeta\left(s,\frac{r}{q}\right).
$$

（$r=q$ 项被 $\chi(q)=0$ 消去，故实际只需 $r=1,\ldots,q-1$；写 $r=1,\ldots,q$ 便于统一。） $\blacksquare$

**定理 4 的证明.** 由命题 7.1 与定理 7.1，$L(s,\chi)$ 是有限个 $\zeta(s,r/q)$ 的线性组合，故可亚纯延拓到 $\mathbb{C}$。可能的极点仅来自各 $\zeta(s,r/q)$ 在 $s=1$ 的简单极点。该极点处的留数为

$$
\lim_{s\to1}(s-1)L(s,\chi)=q^{-1}\sum_{r=1}^q\chi(r).
$$

由引理 5，此和为零当且仅当 $\chi$ 非主。故：

- 若 $\chi\ne\chi_0$，$s=1$ 处留数为 $0$，极点可去，故 $L(s,\chi)$ 全纯延拓到 $\mathbb{C}$；
- 若 $\chi=\chi_0$，$\sum_r\chi_0(r)=\varphi(q)$，故 $s=1$ 为简单极点，留数 $\varphi(q)/q$。

这与 $L(s,\chi_0)=\zeta(s)\prod_{p\mid q}(1-p^{-s})$ 在 $s=1$ 的留数 $\prod_{p\mid q}(1-1/p)=\varphi(q)/q$ 一致。 $\blacksquare$

> **注 7.1　非原始特征**
>
> 若 $\chi$ 由原始特征 $\chi^*$（模 $q^*$，$q^*\mid q$）诱导，则 Euler 乘积比较给出
>
> $$
> L(s,\chi)=L(s,\chi^*)\prod_{\substack{p\mid q\\p\nmid q^*}}\bigl(1-\chi^*(p)p^{-s}\bigr).
> $$
>
> 有限乘积中每个因子 $1-\chi^*(p)p^{-s}$ 是 $s$ 的整函数。故 $L(s,\chi)$ 与 $L(s,\chi^*)$ 有相同的亚纯性质：若 $\chi$ 非主，则 $\chi^*$ 非主，$L(s,\chi^*)$ 全纯，从而 $L(s,\chi)$ 全纯延拓到 $\mathbb{C}$。这补全了定理 4 (2) 对非原始特征的情形。

## 8 证明三：Mellin 变换与 theta 型级数

本证明对原始特征给出 $L(s,\chi)$ 的积分表示，由此得到全平面全纯延拓与函数方程。

### 8.1 Poisson 求和与 theta 模变换

> **引理 8.1　Poisson 求和**
>
> 设 $f\in\mathcal{S}(\mathbb{R})$（Schwartz 函数），$\widehat{f}(\xi)=\int_{\mathbb{R}}f(x)e^{-2\pi ix\xi}\,\mathrm{d}x$。则
>
> $$
> \sum_{n\in\mathbb{Z}}f(n)=\sum_{n\in\mathbb{Z}}\widehat{f}(n).
> $$

**证明.** 令 $F(x)=\sum_{n\in\mathbb{Z}}f(x+n)$。则 $F$ 以 $1$ 为周期且光滑。其 Fourier 系数为

$$
c_k=\int_0^1F(x)e^{-2\pi ikx}\,\mathrm{d}x=\int_0^1\sum_n f(x+n)e^{-2\pi ikx}\,\mathrm{d}x=\int_{\mathbb{R}}f(u)e^{-2\pi iku}\,\mathrm{d}u=\widehat{f}(k).
$$

由 $F$ 光滑，Fourier 级数绝对一致收敛：$F(x)=\sum_k\widehat{f}(k)e^{2\pi ikx}$。取 $x=0$ 得 $\sum_n f(n)=F(0)=\sum_k\widehat{f}(k)$。 $\blacksquare$

> **引理 8.2　Gaussian 积分**
>
> 对 $a>0$，$b\in\mathbb{R}$，
>
> $$
> \int_{\mathbb{R}}e^{-\pi au^2}e^{-2\pi ibu}\,\mathrm{d}u=a^{-1/2}e^{-\pi b^2/a}.
> $$

**证明.** 配方：$-\pi au^2-2\pi ibu=-\pi a(u+ib/a)^2-\pi b^2/a$。由 Cauchy 定理把积分路径平移回实轴，得

$$
\int_{\mathbb{R}}e^{-\pi au^2}e^{-2\pi ibu}\,\mathrm{d}u=e^{-\pi b^2/a}\int_{\mathbb{R}}e^{-\pi au^2}\,\mathrm{d}u=e^{-\pi b^2/a}a^{-1/2}.
$$

$\blacksquare$

> **定义 8.1　theta 型级数**
>
> 设 $\chi$ 为模 $q$ 的原始特征，$q>1$，定义奇偶性 $\delta\in\{0,1\}$ 为
>
> $$
> \delta=
> \begin{cases}
> 0, & \chi(-1)=1\quad(\chi\text{ 偶}),\\
> 1, & \chi(-1)=-1\quad(\chi\text{ 奇}).
> \end{cases}
> $$
>
> 对 $t>0$，定义
>
> $$
> \theta_\chi(t)=\sum_{n\in\mathbb{Z}}n^\delta\chi(n)e^{-\pi n^2t/q},
> $$
>
> 约定 $0^0=1$，$0^1=0$；因 $\chi(0)=0$，$n=0$ 项恒为 $0$。

> **引理 8.3　theta 模变换**
>
> 设 $\chi$ 为模 $q$ 的原始特征。则对所有 $t>0$，
>
> $$
> \theta_\chi(t)=\frac{\tau(\chi)}{i^\delta\sqrt q}\;t^{-1/2-\delta}\;\theta_{\overline{\chi}}(1/t).
> $$

**证明.** 先证 $\delta=0$（偶特征）情形。此时

$$
\theta_\chi(t)=\sum_{n\in\mathbb{Z}}\chi(n)e^{-\pi n^2t/q}.
$$

按 $n=m+kq$（$m=0,\ldots,q-1$，$k\in\mathbb{Z}$）分组，利用 $\chi(m+kq)=\chi(m)$：

$$
\theta_\chi(t)=\sum_{m=0}^{q-1}\chi(m)\sum_{k\in\mathbb{Z}}e^{-\pi(m+kq)^2t/q}.
$$

对固定的 $m$，令 $f_m(x)=e^{-\pi(m+qx)^2t/q}$。计算其 Fourier 变换：

$$
\widehat{f}_m(\xi)=\frac1q\int_{\mathbb{R}}e^{-\pi u^2t/q}e^{-2\pi i(u-m)\xi/q}\,\mathrm{d}u=\frac{e^{2\pi im\xi/q}}{q}\int_{\mathbb{R}}e^{-\pi u^2t/q}e^{-2\pi iu\xi/q}\,\mathrm{d}u.
$$

在引理 8.1 中取 $a=t/q$，$b=\xi/q$，得

$$
\widehat{f}_m(\xi)=(qt)^{-1/2}e^{2\pi im\xi/q}e^{-\pi\xi^2/(qt)}.
$$

由引理 8.1，

$$
\sum_{k\in\mathbb{Z}}e^{-\pi(m+kq)^2t/q}=(qt)^{-1/2}\sum_{\xi\in\mathbb{Z}}e^{2\pi im\xi/q}e^{-\pi\xi^2/(qt)}.
$$

代入 $\theta_\chi(t)$ 并交换有限和与无穷和：

$$
\theta_\chi(t)=(qt)^{-1/2}\sum_{\xi\in\mathbb{Z}}e^{-\pi\xi^2/(qt)}\sum_{m=0}^{q-1}\chi(m)e^{2\pi im\xi/q}.
$$

内层和为 $G(\chi,\xi)$。由引理 5，$G(\chi,\xi)=\overline{\chi(\xi)}\tau(\chi)$。故

$$
\theta_\chi(t)=(qt)^{-1/2}\tau(\chi)\theta_{\overline{\chi}}(1/t).
$$

整理得

$$
\theta_\chi(t)=\frac{\tau(\chi)}{\sqrt q}\,t^{-1/2}\theta_{\overline{\chi}}(1/t).
$$

对 $\delta=1$（奇特征），考虑带辅助参数的级数

$$
\Theta_\chi(t,z)=\sum_{n\in\mathbb{Z}}\chi(n)e^{-\pi(n+z)^2t/q}.
$$

与上面相同的 Poisson 求和给出

$$
\Theta_\chi(t,z)=\frac{\tau(\chi)}{\sqrt{qt}}\sum_{\xi\in\mathbb{Z}}\overline{\chi(\xi)}e^{-\pi\xi^2/(qt)}e^{2\pi i\xi z/q}.
$$

对 $z$ 求导并令 $z=0$：左端给出

$$
\partial_z\Theta_\chi(t,0)=-\frac{2\pi t}{q}\theta_\chi(t).
$$

右端给出

$$
\frac{2\pi i\tau(\chi)}{q\sqrt{qt}}\theta_{\overline{\chi}}(1/t).
$$

比较两端得

$$
\theta_\chi(t)=\frac{\tau(\chi)}{i\sqrt q}\,t^{-3/2}\theta_{\overline{\chi}}(1/t).
$$

统一为

$$
\theta_\chi(t)=\frac{\tau(\chi)}{i^\delta\sqrt q}\;t^{-1/2-\delta}\;\theta_{\overline{\chi}}(1/t).
$$

$\blacksquare$

### 8.2 Mellin 变换与函数方程

**定理 4 (2) 的证明（原始特征情形）.** 先设 $\delta=0$（偶特征）。此时 $\theta_\chi(t)=2\sum_{n\ge1}\chi(n)e^{-\pi n^2t/q}$。对 $\Re(s)>1$，逐项积分：

$$
\int_0^\infty\theta_\chi(t)t^{s/2}\,\frac{\mathrm{d}t}{t}=2\left(\frac{q}{\pi}\right)^{s/2}\Gamma\left(\frac{s}{2}\right)L(s,\chi).
$$

定义完备 $L$ 函数

$$
\Lambda(s,\chi)=\left(\frac q\pi\right)^{s/2}\Gamma\left(\frac s2\right)L(s,\chi),
$$

则

$$
\Lambda(s,\chi)=\frac12\int_0^\infty\theta_\chi(t)t^{s/2}\,\frac{\mathrm{d}t}{t}.
$$

将积分在 $t=1$ 处拆分，对 $\int_0^1$ 作代换 $t=1/u$，利用引理 8.3：

$$
\int_0^1\theta_\chi(t)t^{s/2}\,\frac{\mathrm{d}t}{t}=\frac{\tau(\chi)}{\sqrt q}\int_1^\infty\theta_{\overline{\chi}}(u)u^{(1-s)/2}\,\frac{\mathrm{d}u}{u}.
$$

于是

$$
\Lambda(s,\chi)=\frac12\left[\frac{\tau(\chi)}{\sqrt q}\int_1^\infty\theta_{\overline{\chi}}(u)u^{(1-s)/2}\,\frac{\mathrm{d}u}{u}+\int_1^\infty\theta_\chi(t)t^{s/2}\,\frac{\mathrm{d}t}{t}\right].\tag{$\ast$}
$$

同理，对 $\overline{\chi}$ 在参数 $1-s$ 处写同样的公式：

$$
\Lambda(1-s,\overline{\chi})=\frac12\left[\frac{\tau(\overline{\chi})}{\sqrt q}\int_1^\infty\theta_\chi(t)t^{s/2}\,\frac{\mathrm{d}t}{t}+\int_1^\infty\theta_{\overline{\chi}}(u)u^{(1-s)/2}\,\frac{\mathrm{d}u}{u}\right].\tag{$\ast\ast$}
$$

记 $A=\int_1^\infty\theta_\chi(t)t^{s/2}\,\mathrm{d}t/t$，$B=\int_1^\infty\theta_{\overline{\chi}}(u)u^{(1-s)/2}\,\mathrm{d}u/u$。用 $|\tau|^2=q$ 计算

$$
\frac{\tau(\chi)}{\sqrt q}\Lambda(1-s,\overline{\chi})=\frac12\left(\frac{\tau(\chi)}{\sqrt q}B+A\right)=\Lambda(s,\chi).
$$

故得函数方程

$$
\Lambda(s,\chi)=W(\chi)\Lambda(1-s,\overline{\chi}),\qquad W(\chi)=\frac{\tau(\chi)}{\sqrt q},\qquad |W(\chi)|=1.
$$

对 $\delta=1$（奇特征），同样计算给出

$$
\Lambda(s,\chi)=\left(\frac q\pi\right)^{(s+1)/2}\Gamma\left(\frac{s+1}{2}\right)L(s,\chi)=\frac12\int_0^\infty\theta_\chi(t)t^{(s+1)/2}\,\frac{\mathrm{d}t}{t},
$$

并用引理 8.3 的 $\delta=1$ 情形拆分，得

$$
\Lambda(s,\chi)=\frac{\tau(\chi)}{i\sqrt q}\Lambda(1-s,\overline{\chi}).
$$

统一为

$$
\Lambda(s,\chi)=\left(\frac q\pi\right)^{(s+\delta)/2}\Gamma\left(\frac{s+\delta}{2}\right)L(s,\chi),\qquad
\Lambda(s,\chi)=W(\chi)\Lambda(1-s,\overline{\chi}),
$$

其中 $W(\chi)=\dfrac{\tau(\chi)}{i^\delta\sqrt q}$。

最后证全纯延拓。由 $(\ast)$ 右端两个积分：$\theta_\chi(t)$ 在 $t\to\infty$ 时指数衰减，故对任意 $s\in\mathbb{C}$ 收敛；两个积分在任意紧集上一致收敛。故 $\Lambda(s,\chi)$ 是 $s$ 的整函数。由

$$
L(s,\chi)=\left(\frac{\pi}{q}\right)^{(s+\delta)/2}\frac{\Lambda(s,\chi)}{\Gamma((s+\delta)/2)}
$$

及 $\Lambda$ 整、$1/\Gamma$ 整，知 $L(s,\chi)$ 可全纯延拓到 $\mathbb{C}$。 $\blacksquare$

> **注 8.1　函数方程的额外信息**
>
> 上述积分表示同时给出函数方程 $\Lambda(s,\chi)=W(\chi)\Lambda(1-s,\overline{\chi})$，这是证明一、二所没有的额外信息。对非原始特征 $\chi$，由
>
> $$
> L(s,\chi)=L(s,\chi^*)\prod_{\substack{p\mid q\\p\nmid q^*}}\bigl(1-\chi^*(p)p^{-s}\bigr),
> $$
>
> 全纯性从原始特征 $\chi^*$ 继承。

## 9 证明四：围道积分与 Hankel 表示

本证明通过绕正实轴的 Hankel 围道积分，将 $L(s,\chi)$ 与一个整函数显式联系起来。与证明三不同，本方法不依赖 theta 函数的模变换，也不需要预先知道函数方程，而是直接从 Dirichlet 级数的生成函数出发，用复分析标准的围道操作直接得到全平面延拓。

### 9.1 生成函数的封闭形式

> **定义 9.1　Dirichlet 生成函数**
>
> 设 $\chi$ 为模 $q$ 的特征。对 $\Re(z)>0$，定义
>
> $$
> F_\chi(z)=\sum_{n=1}^{\infty}\chi(n)e^{-nz}.
> $$

> **引理 9.1　封闭形式**
>
> 对 $\Re(z)>0$，
>
> $$
> F_\chi(z)=\frac{\sum_{m=1}^q\chi(m)e^{-mz}}{1-e^{-qz}}.
> $$
>
> 若 $\chi$ 非主，则 $F_\chi$ 在 $z=0$ 处有可去奇点，且
>
> $$
> F_\chi(0)=-\frac1q\sum_{m=1}^q m\chi(m);
> $$
>
> 若 $\chi=\chi_0$，则 $F_{\chi_0}$ 在 $z=0$ 处有简单极点，留数为 $\varphi(q)/q$。

**证明.** 按 $n=m+kq$（$m=1,\ldots,q$，$k\ge0$）分组：

$$
F_\chi(z)=\sum_{m=1}^q\chi(m)e^{-mz}\sum_{k=0}^\infty e^{-kqz}=\frac{\sum_{m=1}^q\chi(m)e^{-mz}}{1-e^{-qz}}.
$$

分子与分母在 $z=0$ 附近解析。展开得

$$
\sum_{m=1}^q\chi(m)e^{-mz}=\sum_{m=1}^q\chi(m)-z\sum_{m=1}^q m\chi(m)+O(z^2),\qquad 1-e^{-qz}=qz+O(z^2).
$$

若 $\chi$ 非主，$\sum_{m=1}^q\chi(m)=0$，故分子为 $-z\sum_m m\chi(m)+O(z^2)$，于是

$$
F_\chi(z)\longrightarrow-\frac1q\sum_{m=1}^q m\chi(m)\qquad(z\to0),
$$

可去奇点。若 $\chi=\chi_0$，$\sum_{m=1}^q\chi_0(m)=\varphi(q)$，故 $F_{\chi_0}(z)\sim\dfrac{\varphi(q)}{qz}$，简单极点，留数 $\varphi(q)/q$。 $\blacksquare$

### 9.2 Hankel 围道与积分表示

> **定义 9.2　Hankel 围道**
>
> 设 $\varepsilon>0$。记 $\mathcal{H}_\varepsilon$ 为从 $+\infty$ 出发、沿正实轴上侧到 $\varepsilon$、逆时针绕过原点沿小圆 $\{|z|=\varepsilon\}$ 一周、再沿正实轴下侧回到 $+\infty$ 的围道。对 $z\in\mathcal{H}_\varepsilon$，取 $z^{s-1}=e^{(s-1)\log z}$，其中 $\log z$ 在围道上取连续分支：沿上侧 $\arg z=0$，绕原点一周后沿下侧 $\arg z=2\pi$。

> **引理 9.2　积分表示**
>
> 设 $\chi$ 为非主特征。对 $\Re(s)>0$，定义
>
> $$
> I(s):=\frac{1}{2\pi i}\int_{\mathcal{H}_\varepsilon}z^{s-1}F_\chi(z)\,\mathrm{d}z.
> $$
>
> 则 $I(s)$ 与 $\varepsilon\in(0,1)$ 无关，且
>
> $$
> L(s,\chi)=e^{-i\pi s}\Gamma(1-s)I(s).
> $$

**证明.** 沿小圆的贡献。由引理 9.1，$F_\chi$ 在 $z=0$ 附近解析（非主情形），$F_\chi(z)=F_\chi(0)+O(z)$。于是

$$
\left|\frac{1}{2\pi i}\int_{|z|=\varepsilon}z^{s-1}F_\chi(z)\,\mathrm{d}z\right|
\le\varepsilon^{\Re(s)}\bigl(|F_\chi(0)|+O(\varepsilon)\bigr)\to0,\qquad\varepsilon\to0,
$$

需 $\Re(s)>0$。故小圆贡献在 $\varepsilon\to0$ 时消失，$I(s)$ 与 $\varepsilon$ 无关。

沿实轴的两侧。上侧 $z=t$，$\arg z=0$，$z^{s-1}=t^{s-1}$，方向 $+\infty\to0$，贡献 $-\int_0^\infty t^{s-1}F_\chi(t)\,\mathrm{d}t$。下侧 $z=te^{2\pi i}$，$\arg z=2\pi$，$z^{s-1}=t^{s-1}e^{2\pi i(s-1)}$，方向 $0\to+\infty$，贡献 $e^{2\pi i(s-1)}\int_0^\infty t^{s-1}F_\chi(t)\,\mathrm{d}t$。合并得

$$
I(s)=\frac{e^{2\pi i(s-1)}-1}{2\pi i}\int_0^\infty t^{s-1}F_\chi(t)\,\mathrm{d}t.
$$

对 $\Re(s)>0$，逐项积分：

$$
\int_0^\infty t^{s-1}F_\chi(t)\,\mathrm{d}t
=\sum_{n=1}^\infty\chi(n)\int_0^\infty t^{s-1}e^{-nt}\,\mathrm{d}t
=\Gamma(s)\sum_{n=1}^\infty\frac{\chi(n)}{n^s}
=\Gamma(s)L(s,\chi).
$$

（积分绝对收敛由 $F_\chi(t)=O(1)$（$t\to0$，因非主 $\sum\chi=0$）与 $|F_\chi(t)|\le e^{-t}$ 型衰减（$t\to\infty$）保证。）因子化简：

$$
e^{2\pi i(s-1)}-1=e^{2\pi is}-1=e^{i\pi s}\bigl(e^{i\pi s}-e^{-i\pi s}\bigr)=2i e^{i\pi s}\sin(\pi s),
$$

故

$$
\frac{e^{2\pi i(s-1)}-1}{2\pi i}=\frac{e^{i\pi s}\sin(\pi s)}{\pi}.
$$

于是

$$
I(s)=\frac{e^{i\pi s}\sin(\pi s)}{\pi}\Gamma(s)L(s,\chi)
=\frac{e^{i\pi s}}{\Gamma(1-s)}L(s,\chi),
$$

其中最后一步用了反射公式 $\Gamma(s)\Gamma(1-s)=\pi/\sin(\pi s)$。整理即得

$$
L(s,\chi)=e^{-i\pi s}\Gamma(1-s)I(s).
$$

$\blacksquare$

### 9.3 I(s) 的整函数性

> **引理 9.3　$I(s)$ 是整函数**
>
> 设 $\chi$ 非主。则 $I(s)$ 可延拓为 $s$ 的整函数，且在正整数 $s=n\ge1$ 处有 $I(n)=0$。

**证明.** 对 $\Re(s)>0$，$I(s)$ 已有定义。对任意整数 $N\ge0$，将 $F_\chi$ 在 $z=0$ 处 Taylor 展开：

$$
F_\chi(z)=\sum_{k=0}^N\frac{F_\chi^{(k)}(0)}{k!}z^k+R_N(z),\qquad R_N(z)=O(z^{N+1}).
$$

代入 $\int_0^\infty t^{s-1}F_\chi(t)\,\mathrm{d}t$ 并拆分为 $\int_0^1+\int_1^\infty$：

$$
\int_0^1t^{s-1}F_\chi(t)\,\mathrm{d}t
=\sum_{k=0}^N\frac{F_\chi^{(k)}(0)}{k!}\frac{1}{s+k}+\int_0^1t^{s-1}R_N(t)\,\mathrm{d}t,
$$

$$
\int_1^\infty t^{s-1}F_\chi(t)\,\mathrm{d}t\quad\text{对任意 }s\in\mathbb{C}\text{ 收敛。}
$$

第一项的和 $\sum_{k=0}^N\dfrac{F_\chi^{(k)}(0)}{k!(s+k)}$ 是 $s$ 的亚纯函数，简单极点在 $s=0,-1,\ldots,-N$；第二项 $\int_0^1t^{s-1}R_N(t)\,\mathrm{d}t$ 由 $R_N(t)=O(t^{N+1})$ 对 $\Re(s)>-(N+1)$ 全纯；第三项对任意 $s$ 全纯。故

$$
\int_0^\infty t^{s-1}F_\chi(t)\,\mathrm{d}t
$$

可延拓到 $\Re(s)>-(N+1)$，成为亚纯函数，简单极点在 $s=0,-1,\ldots,-N$。

乘上因子 $\dfrac{e^{2\pi i(s-1)}-1}{2\pi i}=\dfrac{e^{2\pi is}-1}{2\pi i}$。在 $s=-k$（$0\le k\le N$）附近，

$$
e^{2\pi is}-1=2\pi i(s+k)+O\bigl((s+k)^2\bigr),
$$

故因子在 $s=-k$ 有简单零点，与第一项中 $1/(s+k)$ 的极点相消。因此 $I(s)$ 可延拓到 $\Re(s)>-(N+1)$，且为全纯函数。由 $N$ 任意，$I(s)$ 是整函数。

最后验证 $I(n)=0$（$n\ge1$）。在等式

$$
I(s)=\frac{e^{2\pi is}-1}{2\pi i}\Gamma(s)L(s,\chi)
$$

（对 $\Re(s)>0$）中令 $s=n$：因 $e^{2\pi in}-1=0$ 且 $\Gamma(n)L(n,\chi)$ 有限（$n\ge1$ 在绝对收敛域内），故 $I(n)=0$。 $\blacksquare$

### 9.4 解析延拓的完成

**定理 4 的证明. 非主特征 $\chi$.** 由引理 9.2 与引理 9.3，

$$
L(s,\chi)=e^{-i\pi s}\Gamma(1-s)I(s),
$$

右端每个因子可延拓到 $\mathbb{C}$：$e^{-i\pi s}$ 与 $I(s)$ 均为整函数；$\Gamma(1-s)$ 在 $s=1,2,3,\ldots$ 处有简单极点，其余点全纯。由引理 9.3，$I(n)=0$ 对正整数 $n$ 成立。在 $s=n\ge1$ 附近，

$$
\Gamma(1-s)\sim\frac{(-1)^n}{(n-1)!(s-n)},\qquad I(s)=I'(n)(s-n)+O\bigl((s-n)^2\bigr),
$$

故 $\Gamma(1-s)I(s)$ 在 $s=n$ 处有可去奇点（极限为 $\dfrac{(-1)^n}{(n-1)!}I'(n)$）。于是 $L(s,\chi)$ 可全纯延拓到 $\mathbb{C}$。

**主特征 $\chi=\chi_0$.** 由引理 9.1，$F_{\chi_0}(z)=\dfrac{\varphi(q)}{qz}+O(1)$（$z\to0$）。对 $\Re(s)>1$ 仍可定义 $I(s)$，且上述沿实轴的两侧计算照常进行（此时 $\Re(s)>1$ 保证 $\int_0^\infty t^{s-1}F_{\chi_0}(t)\,\mathrm{d}t$ 在 $t\to0$ 处收敛）。分离奇性：

$$
F_{\chi_0}(t)=\frac{\varphi(q)}{qt}\,\mathbf{1}_{t<1}
+\left(F_{\chi_0}(t)-\frac{\varphi(q)}{qt}\,\mathbf{1}_{t<1}\right),
$$

其中 $F_{\chi_0}(t)-\dfrac{\varphi(q)}{qt}\mathbf{1}_{t<1}$ 在 $t=0$ 附近解析，$F_{\chi_0}(t)$ 在 $t>1$ 指数衰减。于是 $\int_0^\infty t^{s-1}F_{\chi_0}(t)\,\mathrm{d}t$ 对 $\Re(s)>1$ 收敛，且在 $s=1$ 附近有简单极点，留数 $\varphi(q)/q$。

乘上因子 $\dfrac{e^{2\pi i(s-1)}-1}{2\pi i}$：在 $s=1$ 附近，

$$
\frac{e^{2\pi i(s-1)}-1}{2\pi i}=s-1+O\bigl((s-1)^2\bigr),
$$

恰好消去 $1/(s-1)$，故 $I(s)$ 在 $s=1$ 全纯且

$$
I(1)=\frac{\varphi(q)}{q}.
$$

由 $L(s,\chi_0)=e^{-i\pi s}\Gamma(1-s)I(s)$，在 $s=1$ 附近

$$
\Gamma(1-s)=-\frac{1}{s-1}+O(1),\qquad e^{-i\pi s}=-1+O(s-1),\qquad I(s)=\frac{\varphi(q)}{q}+O(s-1),
$$

故

$$
L(s,\chi_0)=\frac{(-1)\cdot(-1)}{s-1}\cdot\frac{\varphi(q)}{q}+O(1)=\frac{\varphi(q)}{q(s-1)}+O(1).
$$

于是 $L(s,\chi_0)$ 在 $s=1$ 有简单极点，留数 $\varphi(q)/q$；由上述 $I(s)$ 的整函数性（主情形只多一个 $s=1$ 处的极点，被 $e^{2\pi is}-1$ 消去），$L(s,\chi_0)$ 在其余点全纯。 $\blacksquare$

> **注 9.1　与证明三的比较**
>
> 围道积分法的主要优势在于：
>
> - 无需 theta 函数的模变换，仅用到初等复分析（Taylor 展开、Cauchy 定理、部分积分）；
> - 直接给出 $L(s,\chi)$ 与整函数 $I(s)$ 的乘积表示 $L(s,\chi)=e^{-i\pi s}\Gamma(1-s)I(s)$，可视为“函数方程的退化形式”（不含 $\chi\mapsto\overline{\chi}$ 的对称性）；
> - 主特征与非主特征统一处理，仅需在 $z=0$ 的局部行为分析上作区分。
