# Chapter1 Small Problems

## 1.1 What is Fibonacci sequence
a sequence of numbers such that any number, except for the first and second, is the sum of the previous two:
    0, 1, 1, 2, 3, 5, 8, 13, 21...

    fib(n) = fib(n-1) + fib(n-2) **n>=2**

## 1.1.1 A first recursion attempt 递归法
**    a recursive method is a method that calls itself**

    `Fib1.java`