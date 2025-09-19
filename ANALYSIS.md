# PA1: Algorithm Analysis - Student Analysis Report

## Instructions

For each algorithm below, determine the exact number of statements executed as a function of n. 

- Count **all** statements that execute, including initializations, loop conditions, and assignments
- Express your final answer as a mathematical function f(n)
- Show your work step by step
- The algorithms are also implemented in Java under src/main/.../AlgorithmAnalysis.java: Modify the classes main method or tests under src/test/.../AlgorithmAnalysisTest.java to help with your analysis.

---

## Algorithm 1 Analysis

input array b of size n

**Pseudocode:**
```
s = 0
t = 1
for i = 1 to n
  s = s + t * b[n-i+1]
  t = 2 * t
```
The innermost loop contains two statements and this loop runs (n-1) times. Before this,
There are two statements which run once each (these are not contained within any sort of loop).
We can therefore say that, for an input of size n, there will be S = 3(n-1) + 2 or 3n - 1 statements called.


---

## Algorithm 2 Analysis

input positive int n

**Pseudocode:**
```
s = 0
for i = 1 to n
  for j = 1 to n
    s = s + i*j
```

The innermost loop runs (n-1) times calls and 2 statements and the loop in which it is contained runs (n-1) times and
calls one statement, so for an input of size n, there should be (2n-2)*(n-1)+1 or 2(n^2) - (4n) + 3 statements called.

---

## Algorithm 3 Analysis

input 3-dim array A of size n × n × n

**Pseudocode:**
```
for i = 1 to n
  for j = 1 to n
    for k = 1 to n
      A[i, j, k] = A[i, j, k] + A[j, k, i] * A[k, i, j]
```

The innermost statements is nested within three loops which each run (n-1) times. The innermost loop calls 2 statements and
all others call 1 statement, so for an input of size n, there should be (2n-2)*(n-1)*(n-1) or 2(n^3) - 6(n^2) - (2n) - 2 called statements.

---

## Algorithm 4 Analysis

input positive int n

**Pseudocode:**
```
s = 0
t = 1
for i = 1 to n
  for j = 1 to i
    t = t*j
    s = s + t
```

The number of times the outermost loop runs i-1 times and i scales linearly with n, but the inner loop runs j-1 times and scales with
n according to a trinagular pattern (1 time if n = 1, 3 times if n = 2, 6 times if n = 3, and so on). The innermost loop calls three
statements each time it runs, so the number of times this specific loop runs is equivalent to 3*(T_n) = 3n(n-1)/2 times. So the total number
of statements called for a positive input of size n is 3*(T_n)*(n-1) + 2 or 2 + ((3(n^3) - 6(n^2) + 3n) / 2) times.

---

## Algorithm 5 Analysis

input positive (assume a power of 2) int n

**Pseudocode:**
```
s = 0
while (n > 1)
  s = s + n
  n = n / 2
```

Assuming every input n is a power of 2, we should expect the "while" loop to run lg(n) times (base 2) - we divide n by 2 each time the loop runs 
and, by definition, a logarithm of n is the number derived from dividing n by the base repeatedly until n = 1. Within the loop, there are 3 statements
called each time the loop runs, so the total number of statements called for an input of size n is (lg(3n)) + 1.

