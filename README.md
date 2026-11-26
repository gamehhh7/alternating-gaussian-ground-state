# The exact ground-state energy of alternating Gaussian chains

[English paper (PDF)](paper-en.pdf) · [English proof](paper-en.md) · [中文论文 (PDF)](paper-zh.pdf) · [中文证明](paper-zh.md) · [Reproducible certificates](verify.py)

Which densities make equal spacing globally optimal for a periodic chain with strictly alternating species, Gaussian attraction between like species and repulsion between unlike species? The manuscript gives the exact answer for every even period in the dilute phase, and the infimum over all even periods in the dense phase.

Scale lengths by the square root of the Gaussian coefficient, and call the scaled mean spacing $h$. Set $V(s)=\sum_{j\in\mathbb Z}(-1)^j e^{-j^2s^2}$. The critical spacing $t_*$ is the unique maximizer of $V(s)/s$, with $2.47416700<t_*^2<2.47416702$. The exact infimum of the energy per particle is

$$
\mathcal E(h)=\begin{cases}
1-(h/t_*)V(t_*),&0<h<t_*,\\
1-V(h),&h\ge t_*.
\end{cases}
$$

At and above $t_*$ every even period has the unique uniform minimizer. Below $t_*$ the infimum is approached by inserting almost coincident neutral pairs into a uniform chain of spacing approaching $t_*$. No strictly ordered finite cell attains the all-period value there.

At fixed $h<t_*$ and sufficiently large even $N$, the fixed-cell infimum is obtained in the collision closure by retaining an equidistant set of sites. Its optimal count is one of the even integers immediately bracketing $Nh/t_*$. The paper gives the leading finite-size correction and its dependence on rounding this count.

The [previous stability note](https://github.com/xiujiang4/alternating-particle-chains/pull/4) obtained the critical number for the pair-insertion upper bound. The [dilute crystallization theorem](https://github.com/xiujiang4/alternating-particle-chains/pull/6) proved global optimality for squared spacing at least 4. This contribution proves the matching lower bound throughout the phase diagram. It draws on the alternating-chain model of [Bétermin, Knüpfer and Nolte](https://doi.org/10.1007/s10955-020-02603-2).

## Reproduce the certificates

Run **python verify.py** with Python 3.9 or later. Exact fractions certify the curvature constants, the 55 supporting-line intervals and the critical root bracket. Independent floating-point tests include direct image sums, 160 closest-pair second differences and an exhaustive mesh of 23,660 ordered four- and six-site cells including coincidences.

## 中文摘要

等距排列全局最优的门槛正是先前由粒子对插入法得到的临界数。以原单位书写，它满足 $2.47416700<b_*<2.47416702$，当且仅当 $ah_{\mathrm{phys}}^2\ge b_*$ 时等距排列在每个偶数周期内均最优。更高密度下，严格有序链可以任意逼近由临界晶格与近重合异号对给出的能量。论文还给出了大周期中最优剩余粒子数及有限周期修正。

AI-generated research manuscript, 26 November 2026. Independent peer review and literature-priority confirmation are outstanding.
