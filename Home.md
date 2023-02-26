# Chapter1 Small Problems

## 1.1 What is Fibonacci sequence
a sequence of numbers such that any number, except for the first and second, is the sum of the previous two:
    0, 1, 1, 2, 3, 5, 8, 13, 21...

    fib(n) = fib(n-1) + fib(n-2) **n>=2**

## 1.1.1 A first recursion attempt 递归法
**    a recursive method is a method that calls itself**
**    infinite recursion/loop

    `Fib1.java` 

## 1.1.2 utilizing base cases
     compiler won't check infinite recursion, it's the duty of the programmer to avoid infinite recursion;

     In a recursive function, a base case serves as a stopping point;
     In the case of the Fibonacci sequence, neither 0 nor 1 is hte sum of the previous two numbers in the sequence. Let's try to specifying them as base cases

    `Fib2.java` 
     `if (n < 2) return n;`

    ** Fib2 limitation
   Don't try calling fib2(40), it may take very long to finish executing! Why? the call tree grows exponentially. 
   ![Every non-base-case call of fib2() results in two more calls of fib2()](https://github.com/zJanet/classic_cs_problems_in_Java/blob/main/chapter_1_smallProblems/fib2.png)
