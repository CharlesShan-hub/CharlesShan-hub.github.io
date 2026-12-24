---
pkm_id: "n_1a2a693ef58"
title: 位运算符
tags:
  - note
date: 2026-12-03
comment:
---

# 位运算符

> 位运算符直接操作整数的二进制位。`&`、`|`、`^` 用在 `boolean` 上时是**逻辑运算**（不短路），用在整型上才是位运算，同名不同义，详见 [operator-logic](operator-logic.md)。

## 运算符一览

| 运算符   | 名称    | 规则                   |
| ----- | ----- | -------------------- |
| `&`   | 按位与   | 两位都是 1 才为 1          |
| `\|`  | 按位或   | 有一位是 1 就为 1          |
| `^`   | 按位异或  | 两位不同为 1              |
| `~`   | 按位取反  | 0 变 1、1 变 0（一元运算符）   |
| `<<`  | 左移    | 低位补 0，相当于乘 2^n       |
| `>>`  | 带符号右移 | 高位补符号位，相当于除 2^n 向下取整 |
| `>>>` | 无符号右移 | 高位补 0，负数会变成大正数       |

`<<`、`>>`、`>>>`、`~` 只能用于整型，`boolean` 没有对应运算；布尔取反用 `!`。

## 按位与/或/异或/取反

为了看着清楚，下面用 4 位演示，实际 `int` 是 32 位：

```java
int a = 0b1100;  // 12
int b = 0b1010;  // 10

System.out.println(a & b); // 0b1000 = 8
System.out.println(a | b); // 0b1110 = 14
System.out.println(a ^ b); // 0b0110 = 6
System.out.println(~a);    // ...11110011 = -13
```

`~` 是对**补码**逐位取反，所以对任意整数都有 `~x == -x - 1`。`~0b1100` 得到 -13，不是 3，也不是 243。

```java
int c = 100;  // 0b01100100
int d = 200;  // 0b11001000

System.out.println(c ^ d);  // 0b10101100 = 172
System.out.println(~100);   // -101
```

异或具有**自反性**：`a ^ b ^ b == a`。同一个数连续异或两次会还原，因此异或常用于简单的加密和解密。

## 位移运算

```java
int x = 5;              // 0000 0101

System.out.println(x << 1);  // 10    左移一位 = 乘 2
System.out.println(x >> 1);  // 2     右移一位 = 除 2 取整
System.out.println(x << 3);  // 40    乘 2^3
```

左移溢出会直接丢掉高位，结果可能变负：

```java
System.out.println(1 << 31);  // -2147483648
```

`>>` 和 `>>>` 的区别只在负数上体现：

```java
int n = -8;                   // 1111 1111 1111 1111 1111 1111 1111 1000

System.out.println(n >> 1);   // -4           高位补 1，保持符号
System.out.println(n >>> 1);  // 2147483644   高位补 0，变成大正数
```

**移位位数会取模**：`int` 只用移位数量的低 5 位（相当于 `n % 32`），`long` 用低 6 位（`n % 64`）

```java
System.out.println(1 << 32);  // 1，不是 0
System.out.println(1 << 33);  // 2
```

## 复合赋值

```java
int flags = 0;

flags |= 0b001;   // 置位：把第 0 位置 1
flags &= ~0b001;  // 清位：把第 0 位置 0
flags ^= 0b001;   // 翻转：第 0 位取反
```

等价于 `flags = flags | 0b001` 这类写法，但只求值一次左操作数，还自带隐式强转。

## 典型用途

**标志位/权限**：一个 `int` 存 32 个开关，每个位代表一种权限或状态。

**颜色拆解**：RGB 打包在一个 int 里，靠移位和掩码取分量

```java
int color = 0xFF3366;

int r = (color >> 16) & 0xFF;  // 255
int g = (color >> 8) & 0xFF;   // 51
int b = color & 0xFF;          // 102
```

**哈希扰动**：`HashMap` 用 `h ^ (h >>> 16)` 把高 16 位混入低位，减少哈希冲突。

**异或找唯一数**：一组数中只有一个出现奇数次，其余都出现偶数次，全部异或起来剩下的就是它，因为 `a ^ a == 0`、`a ^ 0 == a`。

**交换两个数**（原理演示，实际用临时变量更清楚）

```java
int x = 1, y = 2;
x ^= y;
y ^= x;
x ^= y;  // 此时 x=2, y=1
```

## 与逻辑运算的区别

| | 位运算 `& \| ^` | 逻辑运算 `&& \|\|` |
| --- | --- | --- |
| 操作数 | 整型 | `boolean` |
| 短路 | 不存在 | 会短路 |
| 结果 | 整数 | `boolean` |

`&` `|` `^` 用在 `boolean` 上时结果也是 `boolean`，但不短路，两边都会求值；`&&` `||` 只能用于 `boolean` 且短路。

## 参考资料

1. [JLS 15.22 - Bitwise and Logical Operators](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.22)
2. [JLS 15.19 - Shift Operators](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.19)
3. [Oracle Java Tutorials - Bitwise and Bit Shift Operators](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/op3.html)
