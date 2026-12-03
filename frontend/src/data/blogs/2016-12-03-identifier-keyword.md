---
title: "Basics: Identifiers and Keywords in Java and C++"
date: 2026-12-03
tags: [Basics, Java, C++, Interview]
description: "An introduction to identifiers, reserved keywords, contextual keywords, and naming rules in Java and C++."
---

# 1. What Is the Difference Between Identifiers and Keywords?

- **Identifiers** are names used to identify program elements, such as variables, methods, functions, classes, and interfaces.
- **Reserved keywords** are words with predefined meanings in a programming language that cannot be used as ordinary identifiers.
- **Contextual keywords**, or identifiers with special meaning, have predefined meanings only in specific syntactic contexts.

For example, in Java:

```java
int age = 36;
```

- `int` is a keyword.
- `age` is an identifier.
- `36` is an integer literal.
- `=` is an operator.
- `;` is a separator.

# 2. Identifiers in Java

## 2.1 Naming Rules

- An identifier can contain letters, digits, underscores (`_`), dollar signs (`$`), and other permitted Unicode characters.
- An identifier cannot start with a digit.
- Identifiers are case-sensitive.
- Reserved keywords cannot be used as identifiers.
- Boolean literals (`true`, `false`) and the null literal (`null`) cannot be used as identifiers.
- A single underscore (`_`) cannot be used as an identifier starting from Java 9.

| Identifier  | Valid? | Reason                                       |
| ----------- | ------ | -------------------------------------------- |
| `userName`  | Yes    | Valid identifier                             |
| `_count`    | Yes    | Can start with an underscore                 |
| `$price`    | Yes    | Dollar signs are allowed                     |
| `user123`   | Yes    | Digits are allowed after the first character |
| `123user`   | No     | Cannot start with a digit                    |
| `class`     | No     | Reserved keyword                             |
| `user-name` | No     | Hyphens are not allowed                      |
| `_`         | No     | Reserved since Java 9                        |
| `null`      | No     | Null literal                                 |

## 2.2 Naming Conventions

Naming conventions are recommended practices rather than mandatory language rules.

| Program Element | Convention       | Example               |
| --------------- | ---------------- | --------------------- |
| Class           | PascalCase       | `PaymentService`      |
| Interface       | PascalCase       | `PaymentProcessor`    |
| Method          | camelCase        | `processPayment`      |
| Variable        | camelCase        | `paymentAmount`       |
| Constant        | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT`     |
| Package         | lowercase        | `com.example.payment` |

# 3. Keywords in Java

Java 21 has 51 reserved keywords and 17 contextual keywords.

## 3.1 Reserved Keywords

| Category                         | Keywords                                                                                       |
| -------------------------------- | ---------------------------------------------------------------------------------------------- |
| Access control                   | `private`, `protected`, `public`                                                               |
| Type declaration and inheritance | `class`, `interface`, `enum`, `extends`, `implements`                                          |
| Modifiers                        | `abstract`, `final`, `static`, `native`, `strictfp`, `synchronized`, `transient`, `volatile`   |
| Control flow                     | `if`, `else`, `switch`, `case`, `default`, `for`, `while`, `do`, `break`, `continue`, `return` |
| Exception handling               | `try`, `catch`, `finally`, `throw`, `throws`                                                   |
| Package management               | `package`, `import`                                                                            |
| Primitive types                  | `boolean`, `byte`, `char`, `short`, `int`, `long`, `float`, `double`                           |
| Object creation and references   | `new`, `this`, `super`                                                                         |
| Type checking                    | `instanceof`                                                                                   |
| Assertions                       | `assert`                                                                                       |
| No return value                  | `void`                                                                                         |
| Reserved but unused in Java 21   | `const`, `goto`, `_`                                                                           |

Note that `strictfp` is obsolete in modern Java but remains a reserved keyword.

## 3.2 Contextual Keywords

Contextual keywords have special meanings only in particular contexts.

| Category                      | Contextual Keywords                                                                              |
| ----------------------------- | ------------------------------------------------------------------------------------------------ |
| Module system                 | `module`, `open`, `opens`, `exports`, `requires`, `transitive`, `uses`, `provides`, `to`, `with` |
| Record declaration            | `record`                                                                                         |
| Sealed classes                | `sealed`, `non-sealed`, `permits`                                                                |
| Local variable type inference | `var`                                                                                            |
| Switch expressions            | `yield`                                                                                          |
| Pattern matching guards       | `when`                                                                                           |

For example:

```java
var count = 10;
int var = 20;
```

Both statements are valid. In the first statement, `var` enables local variable type inference. In the second statement, `var` is an ordinary variable name.

However, contextual keywords may have additional restrictions depending on where they appear.

# 4. Identifiers in C++

## 4.1 Naming Rules

- An identifier can contain letters, digits, underscores, and permitted Unicode characters.
- An identifier cannot start with a digit.
- Identifiers are case-sensitive.
- Reserved keywords cannot be used as ordinary identifiers.
- Dollar signs (`$`) are not part of standard C++ identifier syntax, although some compilers support them as extensions.

## 4.2 Reserved Identifiers

C++ also reserves certain identifier patterns for the implementation.

| Identifier Pattern                                                      | Example     | Rule              |
| ----------------------------------------------------------------------- | ----------- | ----------------- |
| Contains a double underscore                                            | `my__value` | Reserved          |
| Starts with an underscore followed by an uppercase letter               | `_Value`    | Reserved          |
| Starts with an underscore in the global namespace                       | `_value`    | Reserved          |
| Starts with an underscore followed by a lowercase letter in local scope | `_count`    | Generally allowed |

As a best practice, avoid using leading underscores and double underscores in user-defined names.

# 5. Keywords in C++

## 5.1 Common Reserved Keywords

| Category                      | Keywords                                                                                               |
| ----------------------------- | ------------------------------------------------------------------------------------------------------ |
| Access control                | `public`, `private`, `protected`                                                                       |
| Type declaration              | `class`, `struct`, `union`, `enum`, `typedef`, `using`                                                 |
| Fundamental types             | `bool`, `char`, `short`, `int`, `long`, `float`, `double`, `void`, `signed`, `unsigned`                |
| Control flow                  | `if`, `else`, `switch`, `case`, `default`, `for`, `while`, `do`, `break`, `continue`, `return`, `goto` |
| Exception handling            | `try`, `catch`, `throw`                                                                                |
| Memory management             | `new`, `delete`                                                                                        |
| Type qualifiers               | `const`, `volatile`, `mutable`                                                                         |
| Object-oriented programming   | `virtual`, `explicit`, `friend`, `this`, `operator`                                                    |
| Templates                     | `template`, `typename`, `concept`, `requires`                                                          |
| Type deduction and inspection | `auto`, `decltype`, `sizeof`, `typeid`, `alignof`                                                      |
| Type casting                  | `static_cast`, `dynamic_cast`, `const_cast`, `reinterpret_cast`                                        |
| Compile-time programming      | `constexpr`, `consteval`, `constinit`, `static_assert`                                                 |
| Storage and linkage           | `static`, `extern`, `thread_local`, `inline`                                                           |
| Coroutines                    | `co_await`, `co_return`, `co_yield`                                                                    |
| Literal-related keywords      | `true`, `false`, `nullptr`                                                                             |

This table contains commonly used keywords rather than an exhaustive list.

## 5.2 Identifiers with Special Meaning

C++20 has several identifiers that acquire special meanings in specific contexts:

- `final`
- `override`
- `import`
- `module`

For example:

```cpp
class Base {
public:
    virtual void run() {}
};

class Derived : public Base {
public:
    void run() override {}
};

int main() {
    int override = 10;
}
```

In the class declaration, `override` indicates that a function overrides a virtual function in its base class. Inside `main()`, it is an ordinary identifier.

# 6. Java vs. C++: Key Differences

| Feature                 | Java 21                | C++20                                         |
| ----------------------- | ---------------------- | --------------------------------------------- |
| Case-sensitive          | Yes                    | Yes                                           |
| Can start with a digit  | No                     | No                                            |
| Unicode identifiers     | Supported              | Supported                                     |
| Dollar sign (`$`)       | Allowed                | Non-standard extension                        |
| Single underscore (`_`) | Reserved keyword       | Allowed in certain scopes                     |
| `const`                 | Reserved but unused    | Used for const qualification                  |
| `goto`                  | Reserved but unused    | Supported                                     |
| `auto`                  | Ordinary identifier    | Reserved keyword                              |
| `var`                   | Contextual keyword     | Ordinary identifier                           |
| `final`                 | Reserved keyword       | Identifier with special meaning               |
| `override`              | Ordinary identifier    | Identifier with special meaning               |
| `true`, `false`         | Literals, not keywords | Keywords representing boolean literals        |
| `null`                  | Null literal           | Ordinary identifier                           |
| `nullptr`               | Ordinary identifier    | Keyword representing the null pointer literal |
| `String` / `string`     | Not keywords           | Not keywords                                  |

# 7. Common Interview Questions

## Q1. Is String a keyword in Java?

No. `String` is a class in the `java.lang` package.

## Q2. Is main a keyword?

No. `main` is an identifier in both Java and C++, although it has a special role as a program entry point.

## Q3. Can a keyword be used as a variable name?

A reserved keyword cannot be used as an ordinary variable name. However, a contextual keyword or an identifier with special meaning may be used as a variable name outside its special contexts, subject to language-specific restrictions.

## Q4. Why does Java reserve const and goto?

Java reserves these words but does not implement their corresponding C++ language features. Java uses `final` for certain forms of immutability and structured control-flow statements instead of `goto`.

## Q5. What is the difference between final in Java and final in C++?

In Java, `final` is a reserved keyword that can restrict variable reassignment, method overriding, and class inheritance.

In C++, `final` has special meaning in class and virtual function declarations, where it prevents further inheritance or overriding.

## References

- Java Language Specification, Java SE 21, Chapter 3: Lexical Structure
- cppreference: C++ Keywords
- cppreference: C++ Identifiers