---
pkm_id: "n_1a2a693ef2f"
title: command-javap
tags:
  - note
date: 2026-12-03
comment:
---

# javap 笔记

## 快速入门

`javap` 是 JDK 自带的**类文件反汇编器**，用于查看 `.class` 文件的内部结构。

**注意**：`javap` 不会输出方法体源码，只输出字节码层面的信息。需要完整反编译请用 CFR、JD-GUI 等工具。

### 基本用法
```bash
javap [options] classes
```
类名可写全限定名（如 `java.lang.Object`），也可指定文件路径。

**默认行为**：不带任何选项时，只输出**包、protected 和 public 字段与方法**。

### 常用选项

| 选项 | 作用 |
|------|------|
| `-p` 或 `-private` | 显示**所有**类和成员（含 private） |
| `-c` | 反汇编方法体，输出 **JVM 字节码指令** |
| `-v` 或 `-verbose` | 输出附加信息（栈大小、局部变量数等） |
| `-l` | 显示**行号表**和**局部变量表** |
| `-s` | 输出内部类型签名 |
| `-constants` | 显示 `static final` 常量值 |

## 典型示例

### 案例1

**案例代码**：
```java
public class ReadClass{
    public static void main(String[] args){
        int i = 10;
    }
}  // 编译生成：ReadClass.class
```

**查看方法签名（默认）**：
```bash
javap -c ReadClass.class
```

```bash
public class ReadClass {
  public ReadClass();
    Code:
       0: aload_0
       1: invokespecial #1    // Method java/lang/Object."<init>":()V
       4: return

  public static void main(java.lang.String[]);
    Code:
       0: bipush        10
       2: istore_1
       3: return
}
```

重点研究main方法中的字节码含义：

* bipush指令：将字面量压入操作数栈。
* istore_1指令：将操作数栈中顶部数据弹出，然后将该数据存放到局部变量表的第1个位置。

什么是局部变量表？什么是操作数栈？

* 每个方法在被调用时都会分配一个独立的空间，该空间中又包括局部变量表和操作数栈两个部分。
* 局部变量表用来存储方法中定义的局部变量、方法参数等等，它是在编译时确定大小的，具体的大小可以在字节码中看到。
* 操作数栈用来存储方法执行中的操作数据，操作数栈是一个后进先出（LIFO）的数据结构，Java 虚拟机在执行指令时会将数据压入操作数栈中，然后再从栈中取出数据进行计算。

### 案例2

**案例代码**：
```java
public class ReadClass{
    public static void main(String[] args){
        int i = 10;
        i++;
    }
}
```

**查看方法签名（默认）**：
```shell
javap -c ReadClass.class
```

```shell
public class ReadClass {
  public ReadClass();
    Code:
       0: aload_0
       1: invokespecial #1                  // Method java/lang/Object."<init>":()V
       4: return

  public static void main(java.lang.String[]);
    Code:
       0: bipush        10
       2: istore_1
       3: iinc          1, 1
       6: return
}
```

iinc指令：将局部变量表中第1个位置数据加1