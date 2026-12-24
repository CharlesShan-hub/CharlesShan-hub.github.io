---
pkm_id: "n_1a2a693ef29"
title: 进制转换
tags:
  - note
date: 2026-10-06
comment:
---
# 进制转换


| 进制   | 前缀        | 举例      |
| ---- | --------- | ------- |
| 二进制  | `0b`，`0B` | `0b111` |
| 十进制  | 没有前缀      | `7`     |
| 八进制  | `0`       | `07`    |
| 十六进制 | `0x`，`0X` | `0x7`   |

```java
package com.charles.learnjavase.basic.carrysystem;

import static org.junit.jupiter.api.Assertions.assertEquals;

class Test {

  int num1 = 0b111; // 二进制
  int num2 = 111;   // 十进制
  int num3 = 0111;  // 八进制
  int num4 = 0x111; // 十六进制
  // 求 base 的 n 次方：也就是某个进制里第 n 位的权值
  public static int pow(int base, int n){
    return (int) Math.pow(base, n);
  }

  @org.junit.jupiter.api.Test
  void test(){
    // 从右往左，每一位的权重是 底数^n
    // 0b111 = 1*2^2 + 1*2^1 + 1*2^0 = 4+2+1 = 7
    System.out.println("0b111 = " + pow(2, 2) + "+" + pow(2, 1) + "+" + pow(2, 0)
        + " = " + (pow(2, 2) + pow(2, 1) + pow(2, 0)));
    assertEquals(7, num1);
    // 111 = 1*10^2 + 1*10^1 + 1*10^0 = 100+10+1 = 111
    System.out.println("111 = " + pow(10, 2) + "+" + pow(10, 1) + "+" + pow(10, 0)
        + " = " + (pow(10, 2) + pow(10, 1) + pow(10, 0)));
    assertEquals(111, num2);
    // 0111 = 1*8^2 + 1*8^1 + 1*8^0 = 64+8+1 = 73
    System.out.println("0111 = " + pow(8, 2) + "+" + pow(8, 1) + "+" + pow(8, 0)
        + " = " + (pow(8, 2) + pow(8, 1) + pow(8, 0)));
    assertEquals(73, num3);
    // 0x111 = 1*16^2 + 1*16^1 + 1*16^0 = 256+16+1 = 273
    System.out.println("0x111 = " + pow(16, 2) + "+" + pow(16, 1) + "+" + pow(16, 0)
        + " = " + (pow(16, 2) + pow(16, 1) + pow(16, 0)));
    assertEquals(273, num4);
  }
}
```

```shell
0b111 = 4+2+1 = 7
111 = 100+10+1 = 111
0111 = 64+8+1 = 73
0x111 = 256+16+1 = 273
```
* 进制转换工具：[在线转换工具](https://www.sojson.com/hexconvert.html)
