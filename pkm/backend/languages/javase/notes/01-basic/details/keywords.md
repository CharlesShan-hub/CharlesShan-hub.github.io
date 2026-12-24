---
pkm_id: "n_1a2a693ef51"
title: keywords
tags:
  - note
date: 2026-12-01
comment:
---

# 关键字

### 什么是关键字
* Java 关键字是 Java 编程语言中预定义的具有特殊含义的保留字，这些**保留字不能被用作标识符或变量名**，而是在语法中有特定的用法和限制。
* Java 中**所有的关键字都是小写的**。

## Java关键字总结
* 访问控制：`private` `protected` `public`
* 类、方法和变量修饰符：`abstract` `class` `extends` `final` `implements` `interface` `native` `new` `static` `strictfp` `synchronized` `transient` `volatile`
* 程序控制语句
    - 分支：`if` `else` `switch` `case` `default`
    - 循环：`for` `while` `do` `continue` `break`
    - 返回：`return`
* 错误处理：`try` `catch` `finally` `throw` `throws` `assert`
* 包相关：`import` `package`
* 基本类型：`boolean` `byte` `char` `double` `float` `int` `long` `short` `void` `enum`（`enum` 从 Java 5 启用）
* 变量引用：`super` `this` `instanceof`
* 未启用：`const` `goto` （占着，防止别人使用）
* 保留字：`_`（Java 9 起不能用单个下划线作标识符，只在 lambda 里表示用不到的参数）

## 不是关键字但容易混

* 字面量：`true` `false` `null` 是字面量而非关键字，但同样不能用作标识符。
* 上下文关键字：`var`（Java 10）、`yield`（Java 14）、`record` `sealed` `permits` `non-sealed`（Java 17）、`module` `open` `requires` `exports` `opens` `to` `uses` `provides` `with` `transitive`（模块系统）。它们只在特定位置才有特殊含义，平时仍可当变量名，例如 `var var = 1;`、`String record = "x";` 都是合法的。
