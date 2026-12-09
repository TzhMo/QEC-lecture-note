# The Hamming Parity-Check Matrix and CSS Codes

## Classical parity checks

Consider the seven-bit string $s=1010011$. To add a single parity check (SPC), append one bit $s_8$. Set $s_8=0$ if the first seven bits contain an even number of ones, and set $s_8=1$ if they contain an odd number. The resulting eight-bit string satisfies the even-parity check equation

$$
\bigoplus_{i=1}^{8}s_i=0,
$$

where $\oplus$ denotes addition modulo two. In this example there are four ones, so $s_8=0$. If only $s_4$ flips from $0$ to $1$, the parity changes and the check returns $1$.

This example illustrates two limitations of a single parity check.

1. It detects any odd number of bit flips, but an even number of flips leaves the parity unchanged.
2. Even if exactly one bit flips, the check does not identify its position.

How many checks would it take to locate a single error in a seven-bit word?

## The Hamming code

**Assumption and goal.** At most one bit flips. We want to identify its position and distinguish each of the seven possible single-bit errors from the case of no error.

**Design.** Three binary checks give eight possible outcomes. Assign the outcome $000$ to no error. For a flip at position $j$, choose the three-bit binary representation of $j$ as the desired outcome, or *syndrome*. A flip changes precisely the checks that include that position. For example, the label $101$ for position 5 means that bit 5 must participate in the first and third checks. Writing the seven labels as columns gives the parity-check matrix

$$
H=
\begin{pmatrix}
0&0&0&1&1&1&1\\
0&1&1&0&0&1&1\\
1&0&1&0&1&0&1
\end{pmatrix}.
$$

Each row specifies a check. Each column gives the syndrome of a single-bit error. To see why, write $y=x+e$ for the received word, where $x$ is the transmitted codeword and $e$ is the error vector. Since $Hx=0$, the syndrome is $Hy=He$. If bits 1 and 2 both flip, their columns add to give $001+010=011$, the same syndrome as a flip at position 3. Thus the syndrome identifies the error uniquely under the single-error assumption.

**Code space.** All vector and matrix arithmetic in the classical code is over the binary field $\mathbb F_2$. We write binary words as columns when multiplying them by a matrix. The code is

$$
C=\ker H=\{x\in\mathbb F_2^7:Hx=0\}.
$$

Columns 4, 2, and 1 of $H$ are the three standard basis vectors of $\mathbb F_2^3$, so $\operatorname{rank}H=3$. By the rank–nullity theorem, the code has dimension $k=7-3=4$.

**Encoding.** For $x=(x_1,\ldots,x_7)^{\mathsf T}$, the condition $Hx=0$ is equivalent to

$$
\begin{aligned}
x_4+x_5+x_6+x_7&=0,\\
x_2+x_3+x_6+x_7&=0,\\
x_1+x_3+x_5+x_7&=0.
\end{aligned}
$$

Place the four information bits at positions $3,5,6,7$. The three equations then determine the parity bits $x_4,x_2,x_1$, respectively.

**Code distance.** What is the smallest number of flips that can turn one codeword into a different codeword? Let $H_j$ denote column $j$ of $H$ and $e_j$ the $j$th standard basis vector. Starting from $Hx=0$, one flip gives $H(x+e_j)=H_j\ne0$. Two flips at distinct positions $i,j$ give $H_i+H_j\ne0$, because the columns are distinct. Three flips pass all checks when their columns sum to zero, as in $H_1+H_2+H_3=0$. The minimum distance is therefore $d=3$, giving a classical $[7,4,3]$ code.

**Distance and rank.** For a linear code of positive dimension, $d\leq\operatorname{rank}(H)+1$ because any $\operatorname{rank}(H)+1$ columns are linearly dependent. The rank alone does not determine the distance. For example, changing $H_{3,6}$ from $0$ to $1$ makes columns 6 and 7 identical. The rank remains 3, but flipping bits 6 and 7 now gives zero syndrome. Since no column is zero, the new distance is exactly 2.

**Generalization.** Take all nonzero $r$-bit strings as columns, in binary order, for $r\geq2$. The resulting binary Hamming code has parameters

$$
[\,2^r-1,\;2^r-1-r,\;3\,].
$$

The column count gives the block length, and the rank is $r$ because the standard basis vectors occur among the columns. The distance remains 3 because no column is zero, no two columns coincide, and the first three satisfy $H_1+H_2=H_3$.

## From the Hamming code to quantum error correction

**Goal.** Suppose at most one physical qubit is affected. We want to locate and correct an $X$, $Z$, or $Y$ error on that qubit. Since $Y=iXZ$, a $Y$ error has both an $X$ and a $Z$ component.

**Detecting an $X$ error.** Consider the first row $h_1=0001111$ of $H$. For a computational basis state $|x\rangle=|x_1\cdots x_7\rangle$, the classical check reads $x_4+x_5+x_6+x_7=0$ modulo two. The single-qubit Pauli operators satisfy

$$
X|b\rangle=|b+1\rangle,\qquad Z|b\rangle=(-1)^b|b\rangle,\qquad b\in\mathbb F_2.
$$

Thus the corresponding quantum check is

$$
Z_4Z_5Z_6Z_7|x\rangle=(-1)^{x_4+x_5+x_6+x_7}|x\rangle.
$$

Its eigenvalue is $+1$ for even parity and $-1$ for odd parity. One way to measure this joint parity is to prepare an ancilla in $|+\rangle$, apply a controlled-$Z$ between it and each of qubits 4 through 7, and then measure the ancilla in the $X$ basis. Recording $+1$ as $0$ and $-1$ as $1$, the three $Z$-type checks give column $j$ of $H$ for an $X_j$ error on an encoded state.

**Detecting a $Z$ error.** Use the same parity checks in the basis $|\pm\rangle=(|0\rangle\pm|1\rangle)/\sqrt2$. In this basis,

$$
\begin{aligned}
X|+\rangle&=|+\rangle, & X|-\rangle&=-|-\rangle,\\
Z|+\rangle&=|-\rangle, & Z|-\rangle&=|+\rangle.
\end{aligned}
$$

A $Z$ error flips the two basis labels, and $X$ reads their signs. The row $h_1$ now gives the check $X_4X_5X_6X_7$. An odd number of minus labels on those four qubits gives eigenvalue $-1$. The three $X$-type checks therefore locate a single $Z$ error in the same way. For example, a $Y$ error on qubit 5 gives $101$ in each set of three checks.

**Code space.** What constraint does this $X$-type check impose in the computational basis? Write $|\psi\rangle=\sum_x a_x|x\rangle$. The check flips the last four bits, sending $|x\rangle$ to $|x+h_1\rangle$. Comparing coefficients gives

$$
X_4X_5X_6X_7|\psi\rangle=|\psi\rangle
\quad\Longleftrightarrow\quad
a_x=a_{x+h_1}\quad\text{for every }x.
$$

The $Z$-type checks specify which basis strings can have nonzero amplitude. The $X$-type checks specify which amplitudes must agree.

**Commutativity.** To impose both sets of checks, their generators must commute. Here $H_X=H_Z=H$. Since $XZ=-ZX$, an $X$-type check and a $Z$-type check commute exactly when their supports overlap on an even number of qubits. In matrix form this is the condition $H_ZH_X^{\mathsf T}=0$ over $\mathbb F_2$. Each row of $H$ has weight four, and any two distinct rows overlap on two positions. Thus all six generators commute. They are independent, so their common $+1$ eigenspace has dimension $2^{7-6}=2$. The Steane code encodes **one logical qubit in seven physical qubits**.

More generally, a Calderbank–Shor–Steane (CSS) code is a stabilizer code whose generators can be chosen to be purely $X$-type or purely $Z$-type. The matrices $H_X$ and $H_Z$ may differ, provided $H_ZH_X^{\mathsf T}=0$.

**Logical basis states of the Steane code.** Each column below lists the eight computational basis strings in one logical basis state. Each string in that column has amplitude $1/\sqrt8$.

| Strings in $\lvert0_L\rangle$ | Strings in $\lvert1_L\rangle$ |
|---|---|
| `0000000` | `1111111` |
| `0001111` | `1110000` |
| `0110011` | `1001100` |
| `1010101` | `0101010` |
| `0111100` | `1000011` |
| `1011010` | `0100101` |
| `1100110` | `0011001` |
| `1101001` | `0010110` |

The dual of a binary linear code $C\subseteq\mathbb F_2^n$ is

$$
C^\perp=\{r\in\mathbb F_2^n:r\cdot c=0\text{ for every }c\in C\}.
$$

The first column lists $C^\perp=\operatorname{row}(H)$. Since $HH^{\mathsf T}=0$, every row of $H$ is itself in $C$, so $C^\perp\subseteq C$. The second column lists $\mathbf1+C^\perp$, where $\mathbf1=1111111$. The strings $0000000$ and $1111111$ are representatives of the two cosets. The equal superpositions over these cosets give $|0_L\rangle$ and $|1_L\rangle$, respectively.

### General CSS codes

In a CSS code, the $Z$-type stabilizers detect $X$ errors, and the $X$-type stabilizers detect $Z$ errors. These two sets of checks impose different conditions on the computational-basis expansion of a code state.

Write $|\psi\rangle=\sum_{x\in\mathbb F_2^n}a_x|x\rangle$. The $Z$-type checks determine which basis strings can have nonzero amplitude. For each row $s$ of $H_Z$, the corresponding operator acts as $Z(s)|x\rangle=(-1)^{s\cdot x}|x\rangle$. Thus $a_x$ can be nonzero only if $x$ belongs to the classical code $C=\ker H_Z$.

The $X$-type checks determine which amplitudes must be equal. For each row $r$ of $H_X$, the operator $X(r)$ maps $|x\rangle$ to $|x+r\rangle$. Hence the stabilizer condition $X(r)|\psi\rangle=|\psi\rangle$ requires $a_x=a_{x+r}$. With $D=\operatorname{row}(H_X)$, this gives $a_x=a_{x+d}$ for every $d\in D$.

> [!IMPORTANT]
> The CSS commutation condition $H_ZH_X^{\mathsf T}=0$ is equivalent to $D\subseteq C$.

Under binary addition, $C$ is an abelian group and $D$ is a normal subgroup. The $X$ checks require the amplitudes to be constant on each coset of $D$ in $C$. Each coset gives one normalized logical basis state,

$$
|u+D\rangle=\frac{1}{\sqrt{|D|}}\sum_{v\in D}|u+v\rangle,\qquad u\in C.
$$

The representative $u$ labels the coset. Choosing another representative from the same coset gives exactly the same quantum state. The number of encoded logical qubits is $k=\dim_{\mathbb F_2}(C/D)$, while the number of logical computational basis states is $|C/D|=2^k$.

### Code distance of a CSS code

For a code with at least one logical qubit, let $d_X$ and $d_Z$ denote the minimum weights of nontrivial logical Pauli operators of pure $X$ and pure $Z$ type, respectively. The weight counts the physical qubits on which the operator acts nontrivially.

The operator $X(x)$ sends $|u+D\rangle$ to $|u+x+D\rangle$. This preserves the code space if $x\in C$ and changes the coset if $x\notin D$. Therefore

$$
d_X=\min_{x\in C\setminus D}\operatorname{wt}(x).
$$

The operator $Z(z)$ multiplies each $|u+v\rangle$ by $(-1)^{z\cdot u}(-1)^{z\cdot v}$. For the amplitudes to remain equal within a coset, $z\cdot v$ must vanish for every $v\in D$, so $z\in D^\perp$. The coset $D$ itself always receives phase $+1$. At least one other coset receives phase $-1$ exactly when $z\notin C^\perp$. Hence

$$
d_Z=\min_{z\in D^\perp\setminus C^\perp}\operatorname{wt}(z).
$$

A mixed Pauli operator that acts nontrivially on the code space while preserving it must have a nontrivial logical $X$ or $Z$ component. Its support contains the support of that component. Since pure $X$ and $Z$ operators are also allowed, the overall distance is $d_{\rm CSS}\geq\min(d_X,d_Z)$.

For the Steane code, $D=C^\perp$ and $D^\perp=C$, so both minima are taken over $C\setminus D$. The classical Hamming code has no nonzero word of weight one or two. The weight-three word $1110000$ belongs to $C$ because the first three columns of $H$ sum to zero. It lies outside $D$ because all words in $D$ have even weight. Thus $d_X=d_Z=3$. In particular, $X_1X_2X_3|0_L\rangle=|1_L\rangle$.

### Relation to classical Hamming distance

The Hamming distance between two binary strings is $d_H(u,v)=\operatorname{wt}(u+v)$. For a classical linear code $C$, the minimum distance is

$$
d_{\rm cl}(C)=\min_{\substack{u,v\in C\\u\ne v}}d_H(u,v)
=\min_{x\in C\setminus\{0\}}\operatorname{wt}(x).
$$

For $d_X$, only pairs from different cosets count. Since $u+D\ne v+D$ exactly when $u+v\notin D$,

$$
d_X=\min_{\substack{u,v\in C\\u+D\ne v+D}}d_H(u,v)
=\min_{x\in C\setminus D}\operatorname{wt}(x)
\ge d_{\rm cl}(C).
$$

Similarly, $D^\perp=\ker H_X$ and $C^\perp=\operatorname{row}(H_Z)$. On this side the relevant cosets are those of $C^\perp$ in $D^\perp$, so

$$
d_Z=\min_{\substack{z_1,z_2\in D^\perp\\z_1+C^\perp\ne z_2+C^\perp}}
d_H(z_1,z_2)
\ge d_{\rm cl}(D^\perp).
$$

For the Steane code, $D^\perp=C$ and the weight-three word above attains both lower bounds.

## Logical operators of the Steane code

A logical operator preserves the code space and acts on the encoded qubit. A bar denotes a logical gate. With the logical basis states in the table above, the following physical operations implement logical gates on the code space.

$$
\begin{aligned}
\overline X &= X^{\otimes7}, &
\overline Z &= Z^{\otimes7},\\
\overline H &= H_{\rm Had}^{\otimes7}, &
\overline S &= (S^\dagger)^{\otimes7},\\
\overline{\mathrm{CNOT}}_{A\to B}
&= \prod_{j=1}^{7}\mathrm{CNOT}_{A_j\to B_j}.
\end{aligned}
$$

Here $H_{\rm Had}$ is the single-qubit Hadamard gate, and $A$ and $B$ are two Steane code blocks. With $T=\operatorname{diag}(1,e^{i\pi/4})$ and $S=T^2=\operatorname{diag}(1,i)$, the logical $T$ gate fixes $|0_L\rangle$ and multiplies $|1_L\rangle$ by $e^{i\pi/4}$. Applying $T$ to all seven qubits would give opposite signs to the weight-zero and weight-four terms of $|0_L\rangle$. One way to implement a logical $T$ uses an encoded magic state, a logical CNOT, a measurement, and a conditional logical $S$ correction.
