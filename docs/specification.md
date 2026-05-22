# OMDP39 Protocol Specification

OMDP39 defines a secure **Shamir's Secret Sharing** scheme designed specifically for protecting and splitting **BIP39 mnemonics**. It operates over the prime field **GF(211)** to achieve mathematical correctness and zero leak properties.

---

## 1. Prime Field Arithmetic: GF(211)

The scheme utilizes the prime field $\mathbb{F}_{p}$ where $p = 211$. 
- All additions and subtractions are performed modulo $211$.
- Multiplication is performed modulo $211$.
- Inversion of an element $x \in \mathbb{F}_{211}$ is calculated using Fermat's Little Theorem:
  $$x^{-1} \equiv x^{209} \pmod{211}$$

---

## 2. Polynomial Generation

To split a secret represented by elements $S_0, S_1, \dots, S_{k} \in \mathbb{F}_{211}$ using a threshold $(t, n)$:
1. For each coefficient $i \in [1, t-1]$, a random element $a_i \in \mathbb{F}_{211}$ is generated.
2. The polynomial is defined as:
  $$f(x) = S + a_1 x + a_2 x^2 + \dots + a_{t-1} x^{t-1}$$
3. Shares are computed by evaluating $f(x)$ at unique, non-zero indices $x \in [1, n]$.

---

## 3. Secret Reconstruction

Given any $t$ shares $(x_1, y_1), (x_2, y_2), \dots, (x_t, y_t)$, the secret $S = f(0)$ is reconstructed using Lagrange Interpolation:
$$S = \sum_{i=1}^{t} y_i \prod_{j \neq i} \frac{-x_j}{x_i - x_j} \pmod{211}$$
