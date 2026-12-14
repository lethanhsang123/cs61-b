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

## Establish a cost model

- A cost model specifies which operations we count when analyzing an algorithm.
- Actual execution time depends on many factors (Hardware, OS,...), instead of measuring time in milliseconds, we select a representative operation and count how many times it executes.
- The cost model: $C(N) = the numbers of operations$
- For this exercise, the cost model is: $C(N) = number of println() calls$
- Cost model: Operation selected for counting.
- Cost function $C(N)$: Number of selected operations.
- Runtime $T(N)$: Computational time required.
- Order of growth: Asymptotic classification of the cost.

### Analyze the outer loop

- Runtime: $\Theta(...)$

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
