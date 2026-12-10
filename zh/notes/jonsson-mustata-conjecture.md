---
layout: default
title: "Jonsson-Mustata 猜想的证明"
permalink: /zh/notes/jonsson-mustata-conjecture/
lang: zh
section: notes
page_class: math-note
math: true
---

<div class="note-layout" markdown="1">
<nav class="note-contents" aria-label="笔记目录" markdown="1">

**目录**

1. [弱形式与强形式的等价性](#equivalence)
2. [多项式次数的控制](#degree-bound)
3. [由定理 2.1 推出猜想 A](#counting)
4. [分离性结果](#separation)
5. [消解上的伴随层](#adjoint)
6. [提升截面](#lifting)

[参考文献](#references)

</nav>
<article class="note-body" markdown="1">

在 [Jonsson-Mustata 猜想与强开性猜想](https://zhuanlan.zhihu.com/p/2045102453599769120) 中我们提到了 Jonsson-Mustata 猜想:

> **猜想 A** (Jonsson-Mustata) 令 $$X$$ 是一个 $$\mathbb{Q}$$ 上的有限维的分离 (separated) 正则 (regular) 连通 (connected) 优良 (excellent) 概型. 令 $$\mathfrak{a}_{\bullet}$$ 是 $$X$$ 上的一个非零分次理想列 (这里理想实际上指的是 $$X$$ 上的凝聚理想层), 令 $$\mathfrak{q}$$ 是 $$X$$ 上的一个非零理想. 若跳跃数 (jumping number) $$0 < \mathrm{lct}^{\mathfrak{q}}_{X}(\mathfrak{a}_{\bullet}) < \infty$$, 则
>
> _(弱形式)_ 存在计算 $$\mathrm{lct}^{\mathfrak{q}}(\mathfrak{a}_{\bullet})$$ 的拟单项式 (quasimonomial) 赋值;
>
> _(强形式)_ 任意计算 $$\mathrm{lct}^{\mathfrak{q}}(\mathfrak{a}_{\bullet})$$ 的赋值都是拟单项式赋值.
{: #conjecture-a}

实际上 Jonsson-Mustata [[1]](#ref-1) 将这个猜想化归到了下面的仿射情形:

> **猜想 B** 令 $$X=\mathbb{A}_{k}^{n}$$, 其中 $$k$$ 是一个特征 $$0$$ 的代数闭域, $$n\ge 1$$. 令 $$\mathfrak{a}_{\bullet}$$ 为 $$X$$ 上的非零分次理想列, $$\mathfrak{q}$$ 为 $$X$$ 上的非零理想且 $$0 < \mathrm{lct}^{\mathfrak{q}}_{X}(\mathfrak{a}_{\bullet}) < \infty$$. 进一步假设 $$\mathfrak{a}_{1} \supseteq \mathfrak{m}^{p}$$, 其中 $$p\ge 1$$, 且 $$\mathfrak{m}=\mathfrak{m}_{\xi}$$ 是某个闭点 $$\xi\in X$$ 的定义理想. 则
>
> _(弱形式)_ 存在一个中心 (center) 位于 $$\xi$$ 的拟单项式赋值计算 $$\mathrm{lct}^{\mathfrak{q}}_{X}(\mathfrak{a}_{\bullet})$$;
>
> _(强形式)_ 任意计算 $$\mathrm{lct}^{\mathfrak{q}}_{X}(\mathfrak{a}_{\bullet})$$ 的中心位于 $$\xi$$ 的超越次数等于 $$0$$ 的赋值都是拟单项式赋值.
{: #conjecture-b}

Jonsson-Mustata [[1]](#ref-1) 证明了 [猜想 A](#conjecture-a) 在 $$\dim X \le 2$$ 时成立; 许晨阳 [[2]](#ref-2) 证明了 [猜想 A](#conjecture-a) 的弱形式在 $$\mathfrak{q} = \mathcal{O}_{X}$$ 时成立 (以及 klt pair 情形).

下面对 [猜想 A](#conjecture-a) 的完整证明来自于 GPT 6.2 Astra 的辅助; 详见 [[3]](#ref-3).

## 1. 弱形式与强形式的等价性
{: #equivalence}

这个结果其实并不是真的要完全用到, 我们更需要的是证明中间产生的结果. 我们基于 [猜想 B](#conjecture-b) 的假设来进行证明. 记 $$R=k[x_{1},\ldots,x_{n}]$$, 即 $$X=\mathrm{Spec}\, R$$.

记 $$\lambda = \mathrm{lct}^{\mathfrak{q}}_{X}(\mathfrak{a}_{\bullet}) \in (0,+\infty)$$.

固定一个超越次数为 $$0$$ 的计算 $$\mathrm{lct}^{\mathfrak{q}}_{X}(\mathfrak{a}_{\bullet})$$ 的赋值 $$v$$. 由

$$
p v(\mathfrak{m}) \ge v(\mathfrak{a}_{1}) \ge v(\mathfrak{a}_{\bullet}) > 0,
$$

知 $$v$$ 的中心为 $$\xi$$. 结合 $$\mathrm{tr.deg}(v)=0$$, 知剩余域 $$\kappa(v)$$ 是 $$\kappa(\xi)=k$$ 的代数扩张, 而 $$k$$ 是代数闭域, 因此 $$\kappa(v)=k$$.

由 Abhyankar 不等式, $$v$$ 的有理秩 $$\mathrm{rat.rk}(v) \le n$$. 取 $$b_{1}, \ldots, b_{r}\in R\setminus \{0\}$$ 使得 $$v(b_{i})$$ 构成 $$\Gamma_{v}\otimes_{\mathbb{Z}}\mathbb{Q}$$ 的一组基, 这里 $$r = \mathrm{rat.rk}(v)\le n$$. 令

$$
h=\prod_{i=1}^{r} b_{i}.
$$

> **引理 1.1.** 对任意 $$R$$ 上的赋值 $$w$$, 如果 $$w\ge v$$ 且 $$w(h)=v(h)$$, 则 $$w=v$$.
{: #lemma-1-1}

**证明.** 事实上, 由 $$w\ge v$$ 有 $$w(b_{i})\ge v(b_{i})$$, 再由

$$
w(h) = \sum_{i=1}^{r} w(b_{i}) = \sum_{i=1}^{r} v(b_{i}) = v(h),
$$

可知 $$w(b_{i}) = v(b_{i})$$, $$1\le i \le r$$. 反设 $$w \neq v$$, 即存在 $$g \in R$$ 使得 $$w(g) > v(g)$$. 由 $$(b_{i})$$ 的选取可知, 存在 $$m \ge 1$$ 及 $$e_{i}\in\mathbb{Z}$$ 使得

$$
m v(g) = \sum_{i=1}^{r} e_{i} v(b_{i}).
$$

因此

$$
G := g^{m}\prod_{i=1}^{r} b_{i}^{-e_{i}} \in R[h^{-1}]
$$

满足 $$v(G)=0$$ 且 $$w(G) > 0$$. 注意到这里我们将 $$v$$ 和 $$w$$ 自然地延拓到 $$R[h^{-1}]$$ 上: 例如 $$v(F/h^{j}) := v(F) - jv(h)$$; 且由于 $$w(h)=v(h)$$, 因此在环 $$R[h^{-1}]$$ 上我们依然有 $$w \ge v$$.

由于 $$v(G)=0$$, 可知 $$G$$ 在 $$\kappa(v)=k$$ 中的剩余类是一个非零元素 $$\alpha \in k^{\times}$$. 即

$$
v(G-\alpha) > 0, \qquad w(G-\alpha) = 0.
$$

但是 $$G-\alpha \in R[h^{-1}]$$, 这与上面的 $$w \ge v$$ 矛盾. 即此引理成立. Q.E.D.

---

> **命题 1.2.** 固定 $$N\ge 1$$. 对于 [猜想 A](#conjecture-a) 中的维数不超过 $$N$$ 的概型, 强形式的猜想与弱形式的猜想是等价的.
{: #proposition-1-2}

**证明.** 对任意非零理想 $$\mathfrak{q}\subseteq R$$ 以及 $$R$$ 上的赋值 $$u$$, 记

$$
F_{\mathfrak{q}}(u) := A_{X}(u) + u(\mathfrak{q}).
$$

由于 $$v$$ 计算 $$\lambda$$, 即 $$\lambda v(\mathfrak{a}_{\bullet}) = F_{\mathfrak{q}}(v)$$, 若 $$w \ge v$$, 则根据跳跃数的定义

$$
\mathrm{lct}^{\mathfrak{q}}(\mathfrak{a}_{\bullet})=\inf_{u\in\mathrm{Val}_{X}, \ u(\mathfrak{a}_{\bullet})>0}\frac{F_{\mathfrak{q}}(u)}{u(\mathfrak{a}_{\bullet})}
$$

有

$$
F_{\mathfrak{q}}(w) \ge \lambda w(\mathfrak{a}_{\bullet}) \ge \lambda v(\mathfrak{a}_{\bullet}) = F_{\mathfrak{q}}(v).
$$

取<u>新的辅助理想</u>

$$
\mathfrak{q}_{1} := \mathfrak{q} \cdot (h).
$$

若 $$w \ge v$$ 且 $$w \neq v$$, 则 [引理 1.1](#lemma-1-1) 给出 $$w(h) > v(h)$$. 故

$$
F_{\mathfrak{q}_{1}}(w) = F_{\mathfrak{q}}(w) + w(h) > F_{\mathfrak{q}}(v) + v(h) = F_{\mathfrak{q}_{1}}(v). \tag{1}
$$
{: #eq-1}

取关于 $$v$$ 的赋值理想列 $$\mathfrak{a}_{j}(v) = \{f\in R : v(f) \ge j\}$$. 任取 $$u$$ 为 $$X$$ 上的有中心的赋值, 记

$$
d= u(\mathfrak{a}_{\bullet}(v)).
$$

回忆 $$u(\mathfrak{a}_{\bullet}(v)) = \inf\limits_{v(f) > 0}\dfrac{u(f)}{v(f)}$$, 我们有

$$
u(f) \ge dv(f), \qquad \forall\, f\in R\setminus\{0\}.
$$

设 $$d > 0$$, 并取 $$w=d^{-1}u$$. 则 $$w \ge v$$. 若 $$w \neq v$$, 则由 [(1)](#eq-1) 式有

$$
\frac{A_{X}(u)+u(\mathfrak{q}_{1})}{u(\mathfrak{a}_{\bullet}(v))} = F_{\mathfrak{q}_{1}}(w) > F_{\mathfrak{q}_{1}}(v).
$$

因此:

- $$v$$ 计算 $$\mathrm{lct}^{\mathfrak{q}_{1}}(\mathfrak{a}_{\bullet}(v))$$;
- 且若 $$u$$ 也计算 $$\mathrm{lct}^{\mathfrak{q}_{1}}(\mathfrak{a}_{\bullet}(v))$$, 则必须有 $$u=dv$$.

(这里 $$v$$ 所满足的性质即对应我们提出的 "周赋值" 这一概念)

现在我们假设 [猜想 B](#conjecture-b) 的弱形式成立, 那么如果将 [猜想 B](#conjecture-b) 的弱形式应用于 $$\big(\mathfrak{q}_{1}, \mathfrak{a}_{\bullet}(v)\big)$$, 即存在计算 $$\mathrm{lct}^{\mathfrak{q}_{1}}(\mathfrak{a}_{\bullet}(v))$$ 的拟单项式赋值 $$u$$. 但由上面的结果我们知道 $$u$$ 必须是 $$v$$ 的倍数, 也就是说 $$v$$ 自身也是拟单项式赋值, 这就对应于 [猜想 B](#conjecture-b) 的强形式的成立.

Q.E.D.

---

我们取 $$g_{0}\in \mathfrak{q}$$ 使得 $$v(g_{0}) = v(\mathfrak{q})$$, 再取

$$
g=g_{0}h=g_{0}b_{1}\cdots b_{r}\in \mathfrak{q},
$$

那么我们同上可以得到:

> **推论 1.3.** 任意计算 $$\mathrm{lct}^{(g)}_{X}(\mathfrak{a}_{\bullet}(v))$$ 的赋值都一定是 $$v$$ 的倍数.
{: #corollary-1-3}

这个推论的成立是可以直接从 [命题 1.2](#proposition-1-2) 的证明中看出的.

**注.** 实际上结合 [[4]](#ref-4) 中的结果, 这一推论特别地也证明了有理秩满 (即 $$\mathrm{rat.rk}(v)=n=\dim X$$) 的赋值是周赋值. 到这部分为止主要还都是我们之前所知道的结果.

## 2. 核心技巧: 对多项式次数的控制
{: #degree-bound}

记 $$R=k[x_{1}, \ldots, x_{n}]$$ 以及 $$K=k(x_{1},\ldots, x_{n})$$. 设 $$v$$ 是 $$X=\mathbb{A}_{k}^{n}$$ 上中心位于原点的赋值, 且剩余域 $$\kappa(v) = k$$. 这里 $$k$$ 是特征 $$0$$ 的代数闭域.

我们将证明下面的技术性定理, 并将 [猜想 A](#conjecture-a) 作为推论推出.

> **定理 2.1.** 假设 $$v$$ 计算 $$\mathrm{lct}^{\mathfrak{q}}(\mathfrak{a}_{\bullet}) \in (0, \infty)$$. 则存在 $$0 \neq g\in \mathfrak{q}$$, 以及整数 $$d_{0} \ge \deg (g)$$ 使得: 对任意 $$0 \neq F \in R$$, 整数 $$e \ge 1$$ 以及满足 $$ev(h)=v(F)$$ 的 $$h \in K^{\times}$$, 存在一个多项式 $$G\in R$$ 满足
>
> $$
> v(G-gh) > v(gh), \qquad \deg(G) \le d_{0} + \left\lceil \frac{\deg(F)}{e}\right\rceil.
> $$
>
> 特别地,
>
> $$
> v(G)=v(g)+\frac{v(F)}{e}.
> $$
{: #theorem-2-1}

这里 "特别地" 部分是由于: 对于任意赋值 $$u$$ 有

$$
u(x)\neq u(y)  \quad \Longrightarrow \quad u(x+y) = \min \{u(x), u(y)\}. \tag{2}
$$
{: #eq-2}

## 3. 定理 2.1 $$\Rightarrow$$ 猜想 A
{: #counting}

记 $$R=k[x_{1}, \ldots, x_{n}]$$ 以及 $$K=k(x_{1},\ldots, x_{n})$$. 设 $$v$$ 是 $$X=\mathbb{A}_{k}^{n}$$ 上中心位于原点的赋值, 且剩余域 $$\kappa(v) = k$$. 记 $$\Gamma=\Gamma_{v}=v(K^{\times})$$ 以及 $$r=\mathrm{rat.rk}(v)=\dim_{\mathbb{Q}}(\Gamma\otimes_{\mathbb{Z}}\mathbb{Q})$$.

对任意 $$m\in\mathbb{Z}_{\ge 0}$$, 令

$$
P_{m}=\{f\in R : \deg(f) \le m\}, \qquad S_{m}=\{v(f) : 0 \neq f\in P_{m}\},
$$

并记

$$
T_{m} = \{\gamma\in\Gamma : e\gamma \in S_{em} \text{ 对某个整数 }e\ge 1\text{ 成立}\},
$$

即: $$\gamma\in T_{m}$$ 等价于存在某个 $$e$$ 使得存在次数不超过 $$em$$ 的多项式 $$f$$ 满足 $$v(f)/e=\gamma$$.

取 $$b_{1},\ldots,b_{r}\in R$$ 使得 $$a_{i}=v(b_{i})$$, $$1\le i \le r$$ 组成 $$\Gamma\otimes_{\mathbb{Z}}\mathbb{Q}$$ 的一组基. 令 $$D=\max_{1\le i\le r}\deg(b_{i})$$, 并令 $$L=1+rD$$.

> **引理 3.1.** $$S_{m}$$ 为有限集, 且 $$\lvert S_{m}\rvert=\binom{m+n}{n}$$.
{: #lemma-3-1}

**证明.** 由 [(2)](#eq-2) 式, 有不同赋值取值的多项式一定是在 $$k$$ 上线性独立的, 因此集合 $$S_{m}$$ 是有限集, 并且

$$
\lvert S_{m}\rvert \le \dim_{k} P_{m} = \binom{m+n}{n}.
$$

反过来, 对任意 $$\gamma\in S_{m}$$, 我们取 $$f_{\gamma}\in P_{m}\setminus \{0\}$$ 使得 $$v(f_{\gamma})=\gamma$$. 我们证明 $$(f_{\gamma})_{\gamma \in S_{m}}$$ 张成 $$P_{m}$$. 实际上, 对于任意 $$f\in P_{m}\setminus\{0\}$$, 由定义, 存在某个 $$\gamma$$ 使得 $$v(f)=v(f_{\gamma})$$ $$\implies$$ $$v(f/f_{\gamma})=0$$ $$\implies$$ $$\overline{f/f_{\gamma}}=c\in\kappa(v)^{\times}=k^{\times}$$ $$\implies$$ $$v(f/f_{\gamma}-c) > 0$$ $$\implies$$ $$v(f-cf_{\gamma}) > v(f_{\gamma})=\gamma$$. 类似于上, 我们得到存在 $$\gamma'\neq \gamma$$ 使得 $$v(f-cf_{\gamma}) = v(f_{\gamma'})$$. 依次递推, 我们最终会得到 $$f$$ 可表示为 $$(f_{\gamma})_{\gamma\in S_{m}}$$ 的线性和. 综上我们有:

$$
\lvert S_{m}\rvert = \dim_{k} P_{m} = \binom{m+n}{n}.
$$

Q.E.D.

> **引理 3.2.** 若 $$T_{L}$$ 为有限集, 则 $$r=n$$.
{: #lemma-3-2}

**证明.** 固定 $$m\ge 1$$ 以及 $$f\in P_{m}$$, 记 $$\beta=v(f)\in S_{m}$$. 由 $$a_{i}$$ 的选取知存在 $$d\ge 1$$ 使得

$$
d\beta \in \Lambda := \sum_{i=1}^{r} \mathbb{Z}a_{i}.
$$

通过取余数, 我们可以找到整数 $$0 \le j_{i} < dm$$ 以及 $$\gamma \in\Lambda$$ 使得

$$
d\beta = dm \gamma -\sum_{i=1}^{r}j_{i}a_{i},
$$

即

$$
dm\gamma = d\beta + \sum_{i=1}^{r}j_{i}a_{i} = v\Big(f^{d}\prod_{i=1}^{r}b_{i}^{j_{i}}\Big).
$$

注意到

$$
\deg\Big(f^{d}\prod_{i=1}^{r}b_{i}^{j_{i}}\Big) = d\cdot\deg(f)+\sum_{i=1}^{r}j_{i}\cdot\deg(b_{i}) \le dm+dmrD =dmL.
$$

因此由定义我们有 $$\gamma \in T_{L}$$.

记 $$j_{i}=p_{i}d+s_{i}$$, 其中 $$0 \le p_{i} < m$$ 且 $$0 \le s_{i} < d$$. 则由 $$\gamma\in\Lambda$$ 有

$$
t := m\gamma-\beta-\sum_{i=1}^{r} p_{i}a_{i}\in\Gamma,
$$

并且直接计算可得

$$
dt = \sum_{i=1}^{r} s_{i}a_{i} = v\Big(\prod_{i=1}^{r} b_{i}^{s_{i}}\Big),
$$

其中

$$
\deg\Big(\prod_{i=1}^{r}b_{i}^{s_{i}}\Big)=\sum_{i=1}^{r}s_{i}\cdot \deg(b_{i}) \le drD.
$$

因此由定义我们有 $$t\in T_{rD} \subseteq T_{L}$$.

此时因为 $$\beta=m\gamma - t -\sum_{i=1}^{r}p_{i}a_{i}$$, 也就是说, 下面的映射中

$$
\begin{aligned}
S_{m} \quad &\longrightarrow \quad T_{L}\times T_{L} \times \{0,\ldots,m-1\}^{r} \quad && \longrightarrow \quad T_{L}\times T_{L} \\
\beta \quad &\longmapsto \quad (\gamma,t,p_{1},\ldots,p_{r}) \quad &&\longmapsto \quad (\gamma, t)
\end{aligned}
$$

第一个箭头是单射, 第二个箭头是每个纤维至多为 $$m^{r}$$ 个元素的投影映射. 因此

$$
\lvert S_{m}\rvert \le \lvert T_{L}\rvert^{2}m^{r}.
$$

结合 [引理 3.1](#lemma-3-1) , 我们有

$$
\binom{n+m}{n}\le \lvert T_{L}\rvert^{2}m^{r},
$$

对任意 $$m \ge 1$$ 成立, 其中由假设 $$\lvert T_{L}\rvert$$ 有限. 令 $$m\to \infty$$, 我们得到 $$r\ge n$$. 而 Abhyankar 不等式告诉我们 $$r\le n$$. 因此 $$r=n$$.

Q.E.D.

---

下面我们在假设 [定理 2.1](#theorem-2-1) 成立的前提下去证明 [猜想 B](#conjecture-b) , 即也推出 [猜想 A](#conjecture-a) .

**承认 [定理 2.1](#theorem-2-1) 的前提下推出 [猜想 A](#conjecture-a)/[B](#conjecture-b)**. 不妨设 $$\xi$$ 为原点. 设 $$v$$ 为一个计算跳跃数的超越维数 $$0$$ 的赋值, 则由 $$0 < v(\mathfrak{a}_{\bullet}) \le v(\mathfrak{a}_{1}) \le pv(\mathfrak{m})$$ 知 $$v$$ 的中心也是原点. 同前我们也由 $$\mathrm{tr.deg}(v)=0$$ 可得 $$\kappa(v)=k$$.

取 [定理 2.1](#theorem-2-1) 中算给出的 $$g$$ 和 $$d_{0}$$.

对于任意 $$\gamma\in T_{L}$$, 由定义, 存在 $$e \ge 1$$ 以及 $$0\neq F\in P_{eL}$$ 使得 $$v(F)=e\gamma$$. 由于 $$\gamma\in\Gamma$$, 假设 $$h\in K^{\times}$$ 使得 $$v(h)=\gamma=v(F)/e$$, 则 [定理 2.1](#theorem-2-1) 告诉我们存在某个多项式 $$G\in R$$ 满足

$$
v(G)=v(g)+\frac{v(F)}{e}=v(g)+\gamma
$$

以及 (下面还用到了 $$F\in P_{eL}$$)

$$
\deg(G)\le d_{0}+\left\lceil \frac{\deg(F)}{e}\right\rceil\le d_{0}+L.
$$

由 $$\gamma$$ 的任意性和集合 $$S_{m}$$ 的定义, 我们得到

$$
v(g)+T_{L} \subseteq S_{d_{0}+L}.
$$

其中由 [引理 3.1](#lemma-3-1) 知上式右侧是有限集, 因此左侧的 $$T_{L}$$ 也是有限集. 至此, 由 [引理 3.2](#lemma-3-2) 我们得证 $$\mathrm{rat.rk}(v)=n$$, 即 $$v$$ 是一个 Abhyankar 赋值, 也即为一个拟单项式赋值 ([[1]](#ref-1)).

Q.E.D.

---

回忆 <span class="long-formula" markdown="span">$$S_{m}=\{v(f) : f\in R\setminus \{0\}, \ \deg(f) \le m\}$$</span> 以及 $$L=1+rD$$, 这里 $$v$$ 还是需要满足 $$\mathrm{tr.deg}(v)=0$$ 的假设. 下面是 [定理 2.1](#theorem-2-1) 的推论:

> **推论 3.3.** 令
>
> $$
> \Sigma = \{(m,\beta) : m\in \mathbb{Z}_{\ge 0}, \ \beta\in S_{m}\}
> $$
>
> 并令
>
> $$
> \Sigma^{\mathrm{sat}} = \{\xi\in\mathbb{Z}\times \Gamma : e\xi\in\Sigma \text{ 对某个整数 }e \ge 1\text{ 成立}\}
> $$
>
> 为 $$\Sigma$$ 的 saturation. 则以下等价:
>
> (i) $$v$$ 是拟单项式赋值;
>
> (ii) 存在一个 $$\delta\in\Sigma$$ 使得 $$\delta+\Sigma^{\mathrm{sat}}\subseteq\Sigma$$;
>
> (iii) 在第一个坐标取 $$L$$ 处的点集 $$\Sigma^{\mathrm{sat}}$$ 的切片 (slice) 为有限集.
{: #corollary-3-3}

**证明.** 由第 3 节的定义, 在次数 $$m$$ 处的 $$\Sigma^{\mathrm{sat}}$$ 的切片即为 $$\{m\}\times T_{m}$$.

(i)$$\implies$$(ii): 若 $$v$$ 为拟单项式赋值, 由 [[4]](#ref-4) 中结果知存在某个分次理想列 $$\mathfrak{a}_{\bullet}$$ 和某个非零理想 $$\mathfrak{q}$$ 使得 $$v$$ 计算 $$\mathrm{lct}^{\mathfrak{q}}(\mathfrak{a}_{\bullet})$$, 因此我们可以得到 [定理 2.1](#theorem-2-1) 中对应的 $$d_{0}$$ 和 $$g$$ 并满足相应的条件. 此时令 $$\delta=(d_{0}, v(g))\in\Sigma$$, 由 [定理 2.1](#theorem-2-1) 知此时 (ii) 对此 $$\delta$$ 成立.

(ii)$$\implies$$(iii): 由集合 $$S_{m}$$ 的有限性, 即知成立.

(iii)$$\implies$$(i): 由 [引理 3.2](#lemma-3-2) 即知成立.

Q.E.D.

## 4. 定理 2.1 证明第一步: 分离性结果
{: #separation}

还是不厌其烦地回顾我们的假设. 令 $$v$$ 是中心位于 $$X=\mathbb{A}_{k}^{n}$$ 的原点处的赋值, 且 $$\mathrm{tr.deg}(v)=0$$, 即 $$\kappa(v)=k$$. 假设 $$v$$ 计算某个 $$\mathrm{lct}^{\mathfrak{q}}(\mathfrak{a}_{\bullet})\in (0,\infty)$$. 下面不妨假设 $$v(\mathfrak{m})=1$$.

由 [推论 1.3](#corollary-1-3) 我们可以取该非零多项式 $$g\in\mathfrak{q}$$ 使得: 计算 $$\mathrm{lct}_{X}^{(g)}(\mathfrak{a}_{\bullet}(v))$$ 的赋值一定等于 $$v$$ 的某个正数倍. 特别地,

$$
\mathrm{lct}_{X}^{(g)}(\mathfrak{a}_{\bullet}(v)) = A_{X}(v) + v(g) =: B.
$$

> **引理 4.1.** 令 $$z\in K^{\times}$$ 满足 $$v(z) > 0$$. 则存在整数 $$m\ge 1$$ 以及一个实数 $$\varepsilon > 0$$ 使得
>
> $$
> w(\mathfrak{a}_{m}(v)) \ge m, \quad w(z) \le 0 \quad \implies \quad A_{X}(w)+w(g) > B+\varepsilon
> $$
>
> 对任意中心在 $$X$$ 上的赋值 $$w$$ 均成立.
{: #lemma-4-1}

**证明.** 记 $$\Phi(w)=A_{X}(w)+w(g)$$. 由 $$v(\mathfrak{m})=1$$, 若 $$w(\mathfrak{a}_{m}(v))\ge m$$ 我们有

$$
w(\mathfrak{m}^{m}) \ge w(\mathfrak{a}_{m}(v))\ge m \quad \implies \quad w(\mathfrak{m})\ge 1.
$$

进一步地, 由 log discrepancy 的定义,

$$
A_{X}(w) \ge \sum_{i=1}^{n} w(x_{i}) \ge nw(\mathfrak{m}) \ge n.
$$

因此满足 $$w(\mathfrak{a}_{m}(v))\ge m$$ 以及 $$\Phi(w) \le B+1$$ 的赋值 $$w$$ 落在下面的紧集 ([[1]](#ref-1)) 中:

$$
\mathcal{K} := \big\{ tu : 1\le t \le B+1, \ u(\mathfrak{m})=1, \ A_{X}(u) \le B+1\big\}.
$$

如果 [引理 4.1](#lemma-4-1) 的结论不正确, 那么集合

$$
\mathcal{S}_{j} :=\big\{w\in \mathcal{K} : w(\mathfrak{a}_{j!}(v))\ge j!, \ w(z) \le 0, \ \Phi(w)\le B+1/j\big\}
$$

对于任意 $$j\ge 1$$ 都是非空的. 由 $$A_{X}$$ 的下半连续性 ([[1]](#ref-1)) 知上面的集合 $$\mathcal{S}_{j}$$ 均是闭集 (因此也是紧集). 进一步地, 由于 $$\mathfrak{a}_{p}(v)^{q} \subseteq \mathfrak{a}_{pq}(v)$$, 可知 $$\mathcal{S}_{j}$$ 关于指标 $$j$$ 是递减的. 因此交集 $$\bigcap_{j\ge 1}\mathcal{S}_{j}$$ 非空. 假设 $$w\in \bigcap_{j \ge 1} \mathcal{S}_{j}$$, 则: 对任意 $$p$$ 有 $$w(\mathfrak{a}_{p}(v)) \ge p$$ (取 $$j \ge p$$ 即可) $$\implies$$ $$w(\mathfrak{a}_{\bullet}(v)) \ge 1$$; 并且 $$\Phi(w)\le B$$. 即

$$
B\le Bw(\mathfrak{a}_{\bullet}(v)) \le \Phi(w)\le B,
$$

这里用到了

$$
B = \mathrm{lct}^{(g)}_{X}(\mathfrak{a}_{\bullet}(v))\le \frac{A_{X}(w)+w(g)}{w(\mathfrak{a}_{\bullet}(v))}=\frac{\Phi(w)}{w(\mathfrak{a}_{\bullet}(v))}.
$$

从而 $$w(\mathfrak{a}_{\bullet}(v))=1$$, $$\Phi(w)=B$$, 即 $$w$$ 计算 $$\mathrm{lct}^{(g)}_{X}(\mathfrak{a}_{\bullet}(v))$$. 但由我们对 $$g$$ 的选取可知必须有 $$w=v$$, 但这与 $$w(z) \le 0 < v(z)$$ 相矛盾. 综上, 我们的反设假设不成立, 即 [引理 4.1](#lemma-4-1) 成立.

Q.E.D.

## 5. 定理 2.1 证明第二步: 定义消解上的一个伴随层
{: #adjoint}

令

$$
d_{0}=\max\{\deg(g), \lfloor B \rfloor - n\},
$$

则 $$B < d_{0}+n+1$$.

固定 $$0 \neq F \in R$$, 以及一个整数 $$e \ge 1$$ 和 $$h\in K^{\times}$$ 并满足 $$ev(h)=v(F)$$. 令

$$
T=\frac{F}{h^{e}}, \qquad a=\overline{T}\in \kappa(v)^{\times} = k^{\times}.
$$

若 $$T=a$$, 则 $$h^{e}=a^{-1}F$$, 因此 $$h\in R$$. 此时在 [定理 2.1](#theorem-2-1) 中直接取 $$G=gh$$ 即可.

下面假设 $$T\neq a$$. 由于 $$v(T-a) > 0$$, 我们可以利用 [引理 4.1](#lemma-4-1) 得到对应的 $$m$$ 和 $$\varepsilon$$. 取一个有理数 $$\lambda$$ 满足

$$
B < \lambda < \min \{B+\varepsilon, d_{0}+n+1\}.
$$

记 $$\mathcal{I}_{m}$$ 为 $$\mathbb{P}^{n}$$ 上的凝聚理想层: 在 $$X=\mathbb{A}^{n}\subseteq \mathbb{P}^{n}$$ 的原点处取 $$\mathfrak{a}_{m}(v)$$, 并在原点之外取单位理想. 令 $$H_{\infty} := \mathbb{P}^{n}\setminus X$$.

取射影对数消解 $$\pi : Y \to \mathbb{P}^{n}$$, 使得 $$T$$ 定义一个态射 $$\tau : Y \to \mathbb{P}^{1}$$, 并且 $$\mathcal{I}_{m}\mathscr{O}_{Y}$$ 可逆. 进一步地, 我们还要求

$$
H :=\pi^{*}H_{\infty}, \qquad \mathcal{I}_{m}\mathscr{O}_{Y}=:\mathscr{O}_{Y}(-E)
$$

满足: $$H$$, $$E$$ 和 $$\mathrm{div}_{Y}(F)$$ 的支集以及 $$\mathrm{Exc(\pi)}$$ 构成 SNC boundary.

记 $$\Omega=dx_{1}\wedge \cdots \wedge dx_{n}$$, 以及 $$K_{Y}=\mathrm{div}_{Y}(\pi^{*}\Omega)$$. 令

$$
D := (d_{0}+n+1)H-\frac{\lambda}{m}E-\frac{1}{e}\mathrm{div}_{Y}(F),
$$

并令

$$
\mathcal{L} := \mathscr{O}_{Y}(K_{Y}+\lceil D \rceil).
$$

我们将 $$\mathcal{L}$$ 视为常值层 $$K$$ 的一个子层.

> **引理 5.1.** 我们有 $$H^{1}(Y,\mathcal{L})=0$$.
{: #lemma-5-1}

**证明.** 由于 $$\mathfrak{m}^{m} \subseteq \mathfrak{a}_{m}(v)$$, 我们有 $$\mathfrak{a}_{m}(v)$$ 由次数不高于 $$m$$ 的多项式生成: 对任意 $$f\in\mathfrak{a}_{m}(v)$$, 记 $$f=f_{1}+f_{2}$$, 其中 $$f_{2}\in\mathfrak{m}^{m}\subseteq \mathfrak{a}_{m}(v)$$ 可以由次数为 $$m$$ 的单项式们生成, 并且 $$f_{1}=f-f_{2}\in\mathfrak{a}_{m}(v)$$ 次数不高于 $$m-1$$.

取 $$\mathfrak a_m(v)$$ 的一组次数不超过 $$m$$ 的生成元, 其中包含 $$x_1^m,\ldots,x_n^m$$. 它们的 $$m$$ 次齐次化在 $$X$$ 上生成 $$\mathcal I_m(m)=\mathcal{I}_{m}\otimes\mathscr{O}_{\mathbb{P}^{n}}(m)$$. 在 $$H_\infty=\{X_0=0\}$$ 上，$$\mathcal I_m$$ 是单位理想，而齐次截面 $$X_1^m,\ldots,X_n^m$$ 没有公共零点, 因此这些截面也在 $$H_\infty$$ 的每一点生成相应的茎. 故 $$\mathcal I_m(m)$$ 由这些全局截面生成. 通过拉回到 $$Y$$ 上

$$
\mathscr{O}_{Y}^{\oplus N} \twoheadrightarrow \pi^{*}(\mathcal{I}_{m}(m)) \twoheadrightarrow (\mathcal{I}_{m}\mathscr{O}_{Y})\otimes\pi^{*}\mathscr{O}_{\mathbb{P}^{n}}(m) \simeq \mathscr{O}_{Y}(mH-E).
$$

我们得到一个无基点的除子 $$mH-E$$, 因此 nef.

由于

$$
D \sim_{\mathbb{Q}} (d_{0}+n+1-\lambda)H + \frac{\lambda}{m}(mH-E),
$$

并且 $$H$$ 是 nef 且 big 的 (由 projection formula) 以及 $$\lambda < d_{0}+n+1$$, 因此 $$D$$ 也是 nef 且 big 的. 根据我们对消解 $$\pi$$ 的选取, 知 $$D$$ 的小数部分的支集是 SNC 的. 因此由 **Kawamata-Viehweg 消灭定理** 可知 [引理 5.1](#lemma-5-1) 成立.

Q.E.D.

---

对一个 $$Y$$ 上的素除子 $$P$$, 令赋值 $$w_{P}=\mathrm{ord}_{P}$$ 以及记数值

$$
\ell_{P}=\mathrm{ord}_{P}(H), \quad i_{P}=\mathrm{ord}_{P}(E), \quad A_{P}=1+\mathrm{ord}_{P}(K_{Y/\mathbb{P}^{n}}).
$$

由于 $$\mathrm{div}_{\mathbb{P}^{n}}(\Omega)=-(n+1)H_{\infty}$$, 知 $$K_{Y}$$ 在 $$P$$ 上的系数为

$$
A_{P}-1-(n+1)\ell_{P}.
$$

因此一个有理函数 $$b$$ 属于 $$\mathcal{L}$$ 在 $$P$$ 的广义点 $$\eta_{P}$$ 处的茎当且仅当:

$$
\begin{aligned}
b\in \mathcal{L}_{\eta_{P}} \quad &\Longleftrightarrow \quad w_{P}(b) + \mathrm{coeff}_{P}(K_{Y}+\lceil D \rceil) \ge 0\\
& \Longleftrightarrow \quad w_{P}(b)+A_{P}-1-(n+1)\ell_{P}+\left\lceil (d_{0}+n+1)\ell_{P}- \frac{\lambda}{m}i_{P}-\frac{1}{e}w_{P}(F)\right\rceil \ge 0,
\end{aligned}
$$

即

$$
w_{P}(b)+A_{P}+d_{0}\ell_{P} > \frac{\lambda}{m}i_{P}+\frac{1}{e}w_{P}(F). \tag{3}
$$
{: #eq-3}

> **引理 5.2.** 若 $$b\in \mathcal{L}_{c_{Y}(v)}$$, 则
>
> $$
> A_{X}(v)+v(b) > \frac{\lambda}{m}v(\mathfrak{a}_{m}(v))+\frac{1}{e}v(F).
> $$
{: #lemma-5-2}

**证明.** 令 $$P_{1},\ldots,P_{s}$$ 为通过 $$c_{Y}(v)$$ 的之前所指定的 boudary 的分支, 其局部方程是 $$y_{1},\ldots, y_{s}$$. 令 $$\beta_{j} = v(y_{j}) > 0$$. 因为 $$v(\mathfrak{a}_{m}(v))\ge m$$ 我们有 $$s \ge 1$$. 由于 $$c_{Y}(v)$$ 是位于 $$\pi^{*}X$$ 上的, 所有 $$\ell_{P_{j}}=0$$. 对 $$b\neq 0$$, 记 $$b_{j}=w_{P_{j}}(b)$$. 由于 $$b\in\mathcal{L}_{c_{Y}(v)}$$, 所以 $$b$$ 的所有在 $$c_{Y}(v)$$ 的附近的极点都落在上面说的 boundary 上, 因此

$$
\frac{b}{\prod_{j=1}^{s} y_{j}^{b_{j}}}
$$

在其上是正则的. 我们因此得到

$$
v(b)\ge \sum_{j=1}^{s} \beta_{j}b_{j}.
$$

另一方面, 由消解 $$\pi$$ 的选取直接得到

$$
v(\mathfrak{a}_{m}(v))=\sum_{j=1}^{s} \beta_{j}i_{P_{j}}, \qquad v(F)=\sum_{j=1}^{s}\beta_{j}w_{P_{j}}(F).
$$

由 log discrepancy 的定义我们有:

$$
A_{X}(v) \ge A(r_{(Y,\cdots)}(v)) = \sum_{j=1}^{s}A_{X}(\mathrm{ord}_{P_{j}})v(P_{j}) = \sum_{j=1}^{s} \beta_{j}A_{P_{j}}.
$$

因此由 $$b\in\mathcal{L}_{c_{Y}(v)}$$, 在 [(3)](#eq-3) 式中取 $$P=P_{j}$$ 后两边同乘 $$\beta_{j}$$ 再将所有这些得到的不等式相加即得 [引理 5.2](#lemma-5-2) 中的不等式. 注意到 $$b=0$$ 时结论也是成立的.

Q.E.D.

## 6. 定理 2.1 证明第三步: 提升截面
{: #lifting}

**定理 2.1 的证明.** 考虑 $$Y$$ 的开覆盖

$$
U=\tau^{-1}(\mathbb{P}^{1}\setminus\{0,\infty\}), \qquad V=\tau^{-1}(\mathbb{P}^{1}\setminus\{a\}),
$$

这里的 $$a=\overline{T}\in k^{\times}$$ 见第 5 节最开始的部分. 则 $$v$$ 的中心位于 $$a$$ 之上, 因此在 $$U$$ 中.

> **断言.** $$gh\in\Gamma(U\cap V, \mathcal{L})$$.
{: #claim}

**断言的证明.** 对于任意与 $$U$$ 相交的素除子 $$P$$, 函数 $$T$$ 在 $$P$$ 的广义点处是一个单位, 因此 $$w_{P}(h)=w_{P}(F)/e$$. 因此由 [(3)](#eq-3) 式我们只需证明: 对任意与 $$U\cap V$$ 相交的素除子 $$P$$ 有

$$
A_{P}+w_{P}(g)+d_{0}\ell_{P} > \frac{\lambda}{m}i_{P}. \tag{4}
$$
{: #eq-4}

若 $$i_{P}=0$$, 由 $$A_{P} > 0$$ 以及 $$w_{P}(g) \ge -\deg(g)\cdot \ell_{P}$$ 知 [(4)](#eq-4) 式成立. 若 $$i_{P} > 0$$, 则 $$P$$ 在 $$\mathbb{P}^{n}$$ 上的中心就是原点. 特别地, 此时有 $$\ell_{P}=0$$, 并且赋值 $$w=\dfrac{m}{i_{P}}w_{P}$$ 满足

$$
w(\mathfrak{a}_{m}(v))=m, \qquad w(T-a)=0.
$$

其中上面第二个等式成立是由于 $$T-a$$ 在 $$U\cap V$$ 上是一个单位. 此时由 [引理 4.1](#lemma-4-1) 我们得到

$$
A_{X}(w)+w(g) > B+\varepsilon > \lambda.
$$

从而

$$
A_{P}+w_{P}(g)+d_{0}\ell_{P}=A_{P}+w_{P}(g)=\frac{i_{P}}{m}\big(A_{X}(w)+w(g)\big) > \frac{\lambda}{m}i_{P},
$$

即为 [(4)](#eq-4) 式. [断言](#claim) 得证. Q.E.D.

回到 [定理 2.1](#theorem-2-1) 的证明. 由 [引理 5.1](#lemma-5-1) 我们得到 **Mayer-Vietoris 序列** ($$U\cup V=Y$$)

$$
\Gamma(Y,\mathcal{L}) \longrightarrow \Gamma(U,\mathcal{L})\oplus\Gamma(V,\mathcal{L})\longrightarrow\Gamma(U\cap V,\mathcal{L}) \longrightarrow H^{1}(Y,\mathcal{L})
$$

会给出一个满射

$$
\begin{aligned}
\Gamma(U,\mathcal{L}) \oplus \Gamma(V,\mathcal{L}) &\longrightarrow \Gamma(U\cap V,\mathcal{L})\\
(b_{U}, b_{V}) &\longmapsto b_{V}-b_{U}.
\end{aligned}
$$

由 [断言](#claim), 我们可以取 $$gh$$ 在上面的映射下的一个原像 $$(b_{U},b_{V})$$, 并令

$$
G=b_{V}=gh+b_{U}\in K.
$$

对 $$G-gh$$ 用 [引理 5.2](#lemma-5-2) 我们得到

$$
A_{X}(v)+v(G-gh) > \frac{\lambda}{m}v(\mathfrak{a}_{m}(v)) + \frac{v(F)}{e} \ge \lambda +v(h) > B + v(h) = A_{X}(v) + v(gh).
$$

因此 $$v(G-gh) > v(gh)$$, 我们证明了 [定理 2.1](#theorem-2-1) 的赋值取值部分.

然后我们证明 $$G$$ 是多项式. 我们对 $$G$$ 的极点做控制. 对任意与 $$V$$ 相交的素除子 $$P$$, [(3)](#eq-3) 式说明

$$
w_{P}(G)+A_{P}+d_{0}\ell_{P} > \frac{1}{e}w_{P}(F). \tag{5}
$$
{: #eq-5}

类似地, 对任意与 $$U$$ 相交的素除子 $$P$$, 我们由 [(3)](#eq-3) 式有

$$
w_{P}(G-gh)+A_{P}+d_{0}\ell_{P} > \frac{1}{e}w_{P}(F),
$$

并且对这素除子 $$P$$, 我们前述说明过 $$w_{P}(h)=w_{P}(F)/e$$ 以及 $$w_{P}(g)\ge -\deg(g)\cdot\ell_{P}$$, 因此亦有

$$
w_{P}(gh)+A_{P}+d_{0}\ell_{P} > w_{P}(h)+w_{P}(g)+d_{0}\ell_{P} \ge \frac{1}{e}w_{P}(F).
$$

综合即得 [(5)](#eq-5) 式对与 $$U$$ 相交的除子也是满足的, 即 [(5)](#eq-5) 式是处处成立的.

现在如果 $$Q$$ 是 $$X$$ 上的素除子, 令 $$P$$ 为 $$Q$$ 在 $$Y$$ 上的严格变换, 则 $$w_{P}=\mathrm{ord}_{Q}$$ 且 $$A_{P}=1$$, $$\ell_{P}=0$$. 由于 $$w_{P}(F) \ge 0$$, 我们从 [(5)](#eq-5) 式可以得到 $$\mathrm{ord}_{Q}(G) > -1$$. 而 $$\mathrm{ord}_{Q}(G)$$ 是整数, 即得 $$\mathrm{ord}_{Q}(G)\ge 0$$. 因此 $$G\in R$$ 为多项式.

最后我们给出 $$G$$ 的次数控制. 令 $$P$$ 为 $$H_{\infty}$$ 的严格变换, 我们有 $$A_{P}=\ell_{P}=1$$, 因此 [(5)](#eq-5) 式给出

$$
-\deg(G) + 1 + d_{0} > -\frac{\deg (F)}{e},
$$

由于 $$\deg(G)$$ 是一个整数, 我们即得

$$
\deg(G) \le d_{0}+\left\lceil \frac{\deg(F)}{e}\right\rceil,
$$

即为需要的次数控制.

Q.E.D.

## 参考文献
{: #references}

[1] Jonsson, M. and Mustaţă, M. (2012). Valuations and asymptotic invariants for sequences of ideals. _Ann. inst. Fourier_ **62** 2145–209.
{: #ref-1}

[2] Xu, C. (2020). A minimizing valuation is quasi-monomial. _Ann. of Math._ (2) **191**, no. 3, 1003–1030. [doi:10.4007/annals.2020.191.3.6](https://doi.org/10.4007/annals.2020.191.3.6).
{: #ref-2}

{% assign jm_paper = site.data.ai.papers | where: "id", "jonsson-mustata-conjecture" | first %}
[3] The Jonsson–Mustaţă conjecture on valuations computing asymptotic jumping numbers. [PDF]({{ jm_paper.pdf | relative_url }}).
{: #ref-3}

[4] Jonsson, M. and Mustaţă, M. (2014). An algebraic approach to the openness conjecture of Demailly and Kollár. _J. Inst. Math. Jussieu_ **13**, no. 1, 119–144. [doi:10.1017/S1474748013000091](https://doi.org/10.1017/S1474748013000091).
{: #ref-4}

</article>
</div>
