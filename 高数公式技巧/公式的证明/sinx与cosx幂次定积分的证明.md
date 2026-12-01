# 正弦与余弦幂次定积分的证明

## 条件与证明目标

设 $n$ 为非负整数，记 $I_n=\int_0^{\pi/2}\sin^n x\,dx$。当 $n=0$ 时，被积函数取常数 $1$。要证明正弦和余弦同次幂在 $[0,\pi/2]$ 上的积分相等，并求出共同的值。

## 证明

```mermaid
flowchart TD
    A["正弦与余弦的 n 次幂积分"] -->|"余角换元"| B["两个积分相等，记为 Iₙ"]
    B -->|"分部积分并用 cos²x = 1 − sin²x"| C["Iₙ = (n−1)/n × Iₙ₋₂（n ≥ 2）"]
    C -->|"n 为奇数"| D["递推到 I₁ = 1"]
    C -->|"n 为偶数"| E["递推到 I₀ = π/2"]
```

### 用余角换元证明两个积分相等

一个角的正弦等于其余角的余弦。例如 $\sin 30^\circ=\cos 60^\circ$。取 $t=\frac{\pi}{2}-x$，则 $x=\frac{\pi}{2}-t$，$dx=-dt$。当 $x$ 从 $0$ 变到 $\frac{\pi}{2}$ 时，$t$ 从 $\frac{\pi}{2}$ 变到 $0$。

$$
\begin{aligned}
I_n
&=\int_0^{\pi/2}\sin^n x\,dx\\
&=-\int_{\pi/2}^{0}\sin^n\!\left(\frac{\pi}{2}-t\right)\,dt\\
&=\int_0^{\pi/2}\cos^n t\,dt.
\end{aligned}
$$

积分号前的负号来自 $dx=-dt$。最后一步用余角恒等式变换被积函数，并交换上下限消去负号。

### 用分部积分降低幂次

当 $n\ge2$ 时，把 $\sin^n x$ 拆成 $\sin^{n-1}x\cdot\sin x$。取 $u=\sin^{n-1}x$，$dv=\sin x\,dx$，于是

$$
v=-\cos x,\qquad du=(n-1)\sin^{n-2}x\cos x\,dx.
$$

分部积分公式 $\int_a^b u\,dv=[uv]_a^b-\int_a^b v\,du$ 中，第二项的负号与 $v=-\cos x$ 的负号相乘，得到加号。系数 $n-1$ 来自对 $\sin^{n-1}x$ 求导。

$$
\begin{aligned}
I_n
&=\left[-\sin^{n-1}x\cos x\right]_0^{\pi/2}
 +(n-1)\int_0^{\pi/2}\sin^{n-2}x\cos^2x\,dx\\
&=(n-1)\int_0^{\pi/2}\sin^{n-2}x(1-\sin^2x)\,dx\\
&=(n-1)\int_0^{\pi/2}\bigl(\sin^{n-2}x-\sin^n x\bigr)\,dx\\
&=(n-1)(I_{n-2}-I_n).
\end{aligned}
$$

边界项在 $x=0$ 处因 $\sin^{n-1}0=0$ 而消失，在 $x=\frac{\pi}{2}$ 处因 $\cos\frac{\pi}{2}=0$ 而消失。用 $\cos^2 x=1-\sin^2 x$ 展开后，式中只剩 $I_{n-2}$ 和 $I_n$。把右边的 $-(n-1)I_n$ 移到左边，得到

$$
nI_n=(n-1)I_{n-2},
\qquad
I_n=\frac{n-1}{n}I_{n-2}\quad(n\ge2).
$$

### 按奇偶性递推

递推的两个起点为

$$
I_0=\int_0^{\pi/2}1\,dx=\frac{\pi}{2},
\qquad
I_1=\int_0^{\pi/2}\sin x\,dx=\left[-\cos x\right]_0^{\pi/2}=1.
$$

每次把幂次降低 $2$，所以偶数项最后用到 $I_0$，奇数项最后用到 $I_1$。分别把 $n=2$ 和 $n=3$ 代入递推式，得到

$$
I_2=\frac{1}{2}I_0=\frac{1}{2}\cdot\frac{\pi}{2}=\frac{\pi}{4},
\qquad
I_3=\frac{2}{3}I_1=\frac{2}{3}.
$$

沿各自的奇偶性继续递推。将因子按分母从小到大排列，奇数情形从 $3$ 开始，偶数情形从 $2$ 开始，每次加 $2$，直到 $n$，得到

$$
\int_0^{\pi/2}\sin^n x\,dx
=\int_0^{\pi/2}\cos^n x\,dx
=
\begin{cases}
\displaystyle \frac{2}{3}\cdot\frac{4}{5}\cdots\frac{n-1}{n}, & n\ge3\text{ 为奇数},\\[6pt]
\displaystyle \frac{1}{2}\cdot\frac{3}{4}\cdots\frac{n-1}{n}\cdot\frac{\pi}{2}, & n\ge2\text{ 为偶数}.
\end{cases}
$$

$n=1$ 与 $n=0$ 分别取上面的起点值。
