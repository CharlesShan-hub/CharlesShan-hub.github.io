---
pkm_id: "n_1a2a693ef2a"
title: char
tags:
  - note
date: 2026-12-01
comment:
---

# 字符型变量

## 字符编码
* **ASCII表**：[在线查看](https://www.runoob.com/w3cnote/ascii.html)
* **Unicode转换**：[在线工具](https://tool.chinaz.com/Tools/Unicode.aspx)


## 字符的大小

* `char` 固定 **16 位、2 字节**，由语言规范保证，和平台无关；取值范围是 `0 ~ 65535`（无符号）。
* 三个层面要分开看：

| 层面 | 大小 | 例子 |
| --- | --- | --- |
| 内存中的 `char` | 固定 2 字节 | `'a'`、`'中'` 都是 2 字节 |
| 源文件编码（UTF-8） | 1~3 字节不等 | `'a'` 1 字节，`'中'` 3 字节 |
| `String` 内部存储（Java 9+ 紧凑字符串） | 纯 Latin-1 时 1 字节/字符，否则 2 字节/字符 | `"abc"` 走 Latin-1，`"中"` 走 UTF-16 |

* `char` 是**无符号**的，没有负数，这也是它不能直接和 `byte` 互转的原因之一。


## 字符表示方式
```java
// 字符字面量
char a = 'a';

// ASCII码值
char b = 97;  // 等价于 'a'

// 验证相等性
System.out.println(a == b);  // true

// 获取字符的ASCII码
System.out.println((int) a);  // 97

// 输出字符
System.out.println(b);  // a
```


## 转义字符
允许使用转义字符：

```java
char newline = '\n';
char tab = '\t';
char backslash = '\\';
char quote = '\"';
```


## 字符运算
```java
// 字符参与数值运算
System.out.println('a' + 10);  // 97 + 10 = 107

// 数值转字符
System.out.println((char) 21333);  // 输出：单

// 数值转字符
int radix1 = 10;  // 十进制
int value_int1 = 6;  // 6变成'6'
char value_char1 = Character.forDigit(value_int1 , radix1); 
System.out.println(value_char1);

int radix2 = 16;  // 十六进制  
int value_int2 = 12;  // 12变成'c'  
char value_char2 = Character.forDigit(value_int2 , radix2);  
System.out.println(value_char2);
```


## 码点、码元与代理对

* **码点（code point）**：Unicode 给每个字符分配的编号，如 `'a'` = U+0061、`'中'` = U+4E2D、`'𝄞'` = U+1D11E。
* **码元（code unit）**：存储时的固定宽度单元。`char` 就是一个 **UTF-16 码元**，16 位。
* U+0000 ~ U+FFFF 是 BMP（基本多文种平面），一个码元装得下；U+10000 以上是增补字符，要 2 个码元（高代理 + 低代理）拼成。

`𝄞`（U+1D11E）在 Java 里的样子：

```java
String clef = "𝄞";
System.out.println(clef.length());                         // 2
System.out.println(clef.codePointCount(0, clef.length())); // 1
System.out.println(Integer.toHexString(clef.charAt(0)));   // d834
System.out.println(Integer.toHexString(clef.charAt(1)));   // dd1e
```

* `char c = '𝄞';` 编译报错：`too many characters in character literal`——`char` 字面量只能是一个码元。
* 对应 API：
    - `charAt(i)`：取第 i 个**码元**
    - `codePointAt(i)`：取第 i 个**码点**，返回 `int`
    - `Character.toChars(codePoint)`：码点转成 char 数组
    - `Character.charCount(codePoint)`：一个码点要占几个 char


## 看起来一个字 ≠ 一个 char

| 看起来 | 实际内容 | `length()` | `codePointCount()` |
| --- | --- | --- | --- |
| `a` | 1 个码点 U+0061 | 1 | 1 |
| `中` | 1 个码点 U+4E2D | 1 | 1 |
| 😀 | 1 个码点 U+1F600 | 2 | 1 |
| 🇨🇳 | 2 个地区指示符 | 4 | 2 |
| 👨‍👩‍👧‍👦 | 4 个 emoji + 3 个零宽连接符 ZWJ | 11 | 7 |
| `e\u0301` | e + 组合重音符 U+0301 | 2 | 2 |

* `length()` 返回的是 **char（码元）个数**，不是人眼看到的字数。
* 人眼看到的「一个字」是**字素簇（grapheme cluster）**，可能由多个码点组成；要按字素簇切分，用 `BreakIterator.getCharacterInstance()`，不能拿 `length()` 当字符数。


## 存储原理
字符在计算机内部的存储过程：

1. **存储**：`'a'` → 97 → 二进制 `01100001`
2. **读取**：二进制 `01100001` → 97 → `'a'`
3. **中文**：`'中'` → U+4E2D → 二进制 `0100 1110 0010 1101`（2 字节）
4. **增补字符**：`'𝄞'` → U+1D11E → 拆成代理 `0xD834` + `0xDD1E`，共 4 字节


## 参考资料

1. [JLS 3.10.4 - Character Literals](https://docs.oracle.com/javase/specs/jls/se21/html/jls-3.html#jls-3.10.4)
2. [Java SE 21 API - Character](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Character.html)
3. [Java 教程 - Byte Encodings and Strings](https://docs.oracle.com/javase/tutorial/i18n/text/string.html)
