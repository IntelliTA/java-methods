# Java Methods

## Introduction

Methods in Java are blocks of code that perform a specific task. They help organize code, improve readability, and allow code reuse.

A method is executed when it is called.

---

# Syntax of a Method

```java
returnType methodName(parameters) {
    // method body
}

public class Main {

    static void greet() {
        System.out.println("Hello, World!");
    }

    public static void main(String[] args) {
        greet();
    }
}