# 1 xStep

## Analyze the following loops and determine the asymptotic runtime of each using big Theta notation with respect to N. Assume that System.out.println() runs in constant time.

```java
int x = 7;
while(x < N + 14) {
    System.out.println("tidal wave");
    x++;
}
```

- Runtime: $\Theta(N)$

```java
for (int x = 1; x <  N; x ++) {
    for (int y = 1; y < N; y ++) {
        System.out.println("amethyst");
    }
}
```

- Runtime: $\Theta(N^{2})$

```java
for (int x = 1; x < N; x *= 2) {
    for (int y = 1; y < N; y++) {
    System.out.println("flamewall");
    }
}
```

### Deriving the outer loop interation count using a recurrence relation:

$$
\begin{aligned}
        x_{0} = 1 \\
        x_{1} = 2x_{0} = 2 \\
        x_{2} = 2x_{1} = 2^{2} \\
        x_{k} = 2^{k} \\
\end{aligned}
$$

The loop terminates when: $x_{k} >= N$
-> $2^{k} >= N$
-> $log_{2}(2^{k}) >= log_{2}(N)$
-> $klog_{2}(2) >= log_{2}(N)$
-> $k\multiply1 >= log_{2}(N)$
-> $k >= log_{2}(N)$

- Because the loop terminates as soon as the inequality becomes true, therefore, we need the smallest integer k satisfying this condition
  -> Ceiling = k = $\lceil log_{2}(N) \rceil$
- The exact iteration count is: $C(N) = \lceil log_{2}(N) \rceil$
- However, asymptotic analysis does not require us preserve every detail of the exact operation count.
- We want to determine how the function grows as N becoms arbitrarily large.
- The formal definition of Big Theta is: $f(N) \in \Theta(g(N))$ if there exist positive constants c1, c2, $N_{0}$ such that: $0 <= c1g(N) <= f(N) <= c2g(N)$ for every $N >= N_{0}$

- Runrime: $\Theta(...)$

```java
for (int x = 2; x < N; x += 2) {
    for (int y = 1; y < 1000000; y) {
    System.out.println("anathema");
    }
}
```

- Runtime: $\Theta(N)$

```java
for (int x = 3; x < N * N * N; x *= 3) {
    System.out.println("nullscapes");
}
```

- Runtime: $\Theta(...)$

```java
for (int x = 6; x < N; x += 6) {
    for (int y = x; y < N; y += 6) {
    System.out.println("grief");
    }
}
```

- Runtime: $\Theta(N^{2})$

# 2 I am Speed

# 3 Disjoint Sets
