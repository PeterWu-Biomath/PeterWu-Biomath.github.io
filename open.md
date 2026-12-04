---
layout: page
title: Open Problems
permalink: /open/
---

A list of open problems I'm interested in.

## 1. Primes of the form $n^2+1$

Are there infinitely many positive integers $n$ for which $n^2+1$ is prime?
Equivalently, are there infinitely many Gaussian primes of the form $n+i$?
This invites an analogy with Dirichlet's theorem on primes in arithmetic
progressions: might a suitable Fourier expansion reduce the question to the
analytic behavior of L-functions? The difficulty is that the condition
$\operatorname{Im}(z)=1$ is additive, whereas the characters underlying Dirichlet
and Hecke L-functions are multiplicative. An additive Fourier expansion does not
directly yield the Euler products that make those L-functions effective, so the
analogy does not immediately provide a method of proof.

## 2. Density of positive terms in a recursive sequence

Consider the following sequence: let $f_{-1}=-1$, $f_0=1$, and

$$
f_n=1-\frac{f_{n-1}}{f_{n-2}}\qquad(n\geq 1).
$$

Does the set of indices for which $f_n>0$ have natural density $3/4$? In other words, is

$$
\lim_{N\to\infty}\frac{1}{N}\#\{0\leq n<N:f_n>0\}=\frac{3}{4}?
$$

See the [Math Stack Exchange discussion](https://math.stackexchange.com/questions/5130852/).

## 3. Is $3^{3^{3^3}}+4$ prime?

Is the integer

$$
3^{3^{3^3}}+4=3^{3^{27}}+4
$$

prime? Exponentiation is interpreted from the top down.
Although the question may look like a joke, the reported computation has found
no prime divisor below $184{,}300{,}000{,}000{,}000{,}000$.
This does not establish primality, but makes the question more intriguing.

[Original discussion (in Chinese)](https://www.zhihu.com/question/554196177).

## 4. The degree-57 Moore graph

Does there exist a Moore graph of degree $57$ and diameter $2$?
Such a graph would have $57^2+1=3250$ vertices. Equivalently, does there exist
a strongly regular graph with parameters

$$
(v,k,\lambda,\mu)=(3250,57,0,1)?
$$

This is the only unresolved case in the classification of Moore graphs of
diameter $2$: the possible degrees are $2$, $3$, $7$, and $57$, and examples
are known for the first three.

Although the question is finite, a direct search must contend with an enormous
space of possible graphs on $3250$ vertices. The common-neighbor conditions
couple choices throughout the graph, so a locally valid partial construction
may lead to a contradiction only much later. Moreover, one cannot restrict the
search to highly symmetric graphs: any such Moore graph would fail to be
vertex-transitive, ruling out many standard construction methods.

See [a translation of Makhnev's work](/assets/Makhnev.pdf) and
[Brouwer's discussion of the problem and a claimed nonexistence proof](https://aeb.win.tue.nl/preprints/3250.pdf).

**Update (2026-11-21):** We construct a graph with 30 branch parents and 56
leaves per branch using incidence in the affine plane over $\mathbb{F}_{29}$. It
has parent degree 56, leaf degree 30, a perfect matching between every pair of
leaf sets, and girth five. These properties make it a potential 30-subgraph
under Smith and Montemanni's definition.
[PDF](/assets/thirty_branches.pdf) · [Python code](/assets/semiplane_branches.py).

## 5. Why does the 3d Ising model sit at a corner of the conformal bootstrap bound?

In the conformal bootstrap for three-dimensional unitary conformal field theories
with $\mathbb{Z}\_2$ symmetry, crossing symmetry and unitarity of the four-point
function $\langle \sigma \sigma \sigma \sigma \rangle$ restrict the scaling
dimensions $(\Delta\_\sigma, \Delta\_\epsilon)$ of the lowest $\mathbb{Z}\_2$-odd
and $\mathbb{Z}\_2$-even scalar operators to an allowed region in the
$(\Delta\_\sigma, \Delta\_\epsilon)$ plane.

Numerical bounds show that the upper boundary of this allowed region develops a
sharp kink (corner), and the critical 3d Ising model
$(\Delta\_\sigma \approx 0.518149,\; \Delta\_\epsilon \approx 1.412625)$ appears
to lie precisely at this corner—becoming isolated in a tiny island once mixed
correlators are included. Why do the scaling dimensions of the 3d Ising CFT sit
at a corner of the bootstrap allowed region? While the phenomenon is backed by
extensive numerical evidence and heuristic explanations (such as operator
decoupling along the boundary), there is still no rigorous analytic proof that
the kink exists or that the 3d Ising model saturates the bound.

See El-Showk et al. (2012), [*Solving the 3D Ising Model with the Conformal Bootstrap*](https://arxiv.org/abs/1203.6064).

<figure style="text-align: center; margin: 1.5em 0;">
  <img src="/assets/ising-bootstrap-fig4.png" alt="3d Ising model at the corner of the conformal bootstrap allowed region" style="display: block; margin: 0 auto; max-width: 100%; height: auto;">
  <figcaption style="margin-top: 0.5em; font-size: 0.9em; font-style: italic;">
    Figure 4 from El-Showk et al. (<a href="https://arxiv.org/abs/1203.6064">arXiv:1203.6064</a>): close-up of the kink in the $(\Delta_\sigma, \Delta_\epsilon)$ allowed region with the 3d Ising model error box.
  </figcaption>
</figure>
