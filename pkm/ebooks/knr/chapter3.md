---
title: K&R C Chapter 3
tags:
  - book
date: 2026-12-14
comment:
---
# Chapter 3 - Control Flow

The control-flow of a language specify the order in which computations are performed. We have already met the most common control-flow constructions in earlier examples; here we will complete the set, and be more precise about the ones discussed before.
语言的控制流（control-flow）规定了计算执行的顺序。在前面的例子中，我们已经遇到过最常见的控制流结构；这里我们将补全这套结构，并对之前讨论过的那些做更精确的说明。
## 3.1 Statements and Blocks

An expression such as `x = 0` or `i++` or `printf(...)` becomes a statement when it is followed by a semicolon, as in
像 `x = 0` 或 `i++` 或 `printf(...)` 这样的表达式，其后跟一个分号之后就成为语句，如下所示：
```c
x = 0;
i++;
printf(...);
```

In C, the semicolon is a statement terminator, rather than a separator as it is in languages like Pascal.
在 C 中，分号是语句的结束符（terminator），而不是像 Pascal 等语言中那样的分隔符。

Braces `{` and `}` are used to group declarations and statements together into a compound statement, or block, so that they are syntactically equivalent to a single statement. The braces that surround the statements of a function are one obvious example; braces around multiple statements after an `if`, `else`, `while`, or `for` are another. (Variables can be declared inside any block; we will talk about this in Chapter 4.) There is no semicolon after the right brace that ends a block.
花括号 `{` 和 `}` 用于把声明和语句组合在一起，构成复合语句（compound statement），或称为块（block），使得它们在语法上等价于单条语句。围绕函数体语句的花括号就是一个明显的例子；`if`、`else`、`while` 或 `for` 之后的多条语句用花括号括起来是另一个例子。（变量可以在任何块内声明；我们将在第 4 章讨论这一点。）结束块的右花括号之后不跟分号。
## 3.2 If-Else

The if-else statement is used to express decisions. Formally the syntax is
if-else 语句用于表达判定。形式化的语法是

```c
if (expression)
    statement1
else
    statement2
```

where the else part is optional. The expression is evaluated; if it is true (that is, if `expression` has a non-zero value), `statement1` is executed. If it is false (`expression` is zero) and if there is an else part, `statement2` is executed instead.
其中 else 部分是可选的。先对该表达式求值；如果为真（即 `expression` 的值非零），就执行 `statement1`。如果为假（`expression` 为零）且存在 else 部分，则转而执行 `statement2`。

Since an if tests the numeric value of an expression, certain coding shortcuts are possible. The most obvious is writing
由于 if 测试的是表达式的数值，所以某些编码捷径是可能的。最明显的做法是写
```c
if (expression)
```

instead of
而不是

```c
if (expression != 0)
```

Sometimes this is natural and clear; at other times it can be cryptic.
有时这既自然又清晰；而另一些时候它可能晦涩难懂。

Because the else part of an if-else is optional, there is an ambiguity when an else if omitted from a nested if sequence. This is resolved by associating the else with the closest previous else-less if. For example, in
因为 if-else 的 else 部分是可选的，所以当 else 从嵌套的 if 序列中被省略时就会产生歧义。解决方法是让 else 与最靠近的、尚无 else 的 if 相关联。例如，在

```c
if (n > 0)
    if (a > b)
        z = a;
    else
        z = b;
```

the else goes to the inner if, as we have shown by indentation. If that isn't what you want, braces must be used to force the proper association:
中，else 归属于内层的 if，我们已用缩进表明了这一点。如果这不是你想要的，就必须使用花括号来强制正确的关联：

```c
if (n > 0) {
    if (a > b)
        z = a;
}
else
    z = b;
```

The ambiguity is especially pernicious in situations like this:
**在像下面这样的情形中，这种歧义尤其有害**：(我第一次还没看出来！真的坑啊这个)

```c
if (n > 0)
    for (i = 0; i < n; i++)
        if (s[i] > 0) {
            printf("...");
            return i;
        }
else /* WRONG */
    printf("error -- n is negative\n");
```

The indentation shows unequivocally what you want, but the compiler doesn't get the message, and associates the else with the inner if. This kind of bug can be hard to find; it's a good idea to use braces when there are nested ifs.
缩进明确无误地表明了你想要的含义，但编译器接收不到这个信息，它会把 else 与内层的 if 相关联。这类 bug 可能很难发现；在有嵌套 if 的时候使用花括号是个好主意。

By the way, notice that there is a semicolon after `z = a` in
顺便注意，在下面的代码中 `z = a` 之后有一个分号：

```c
if (a > b)
    z = a;
else
    z = b;
```

This is because grammatically, a statement follows the if, and an expression statement like `z = a;` is always terminated by a semicolon.
这是因为从语法上讲，if 后面跟的是一条语句，而像 `z = a;` 这样的表达式语句总是以分号结束。

## 3.3 Else-If

The construction
如下这种构造

```c
if (expression)
    statement
else if (expression)
    statement
else if (expression)
    statement
else if (expression)
    statement
else
    statement
```

occurs so often that it is worth a brief separate discussion. This sequence of if statements is the most general way of writing a multi-way decision. The expressions are evaluated in order; if an expression is true, the statement associated with it is executed, and this terminates the whole chain. As always, the code for each statement is either a single statement, or a group of them in braces.
出现得如此频繁，值得单独简要讨论一下。这种 if 语句序列是编写多路判定最一般的方式。各表达式按顺序求值；如果某个表达式为真，就执行与之关联的语句，并终止整条链。与通常一样，每条语句的代码要么是单条语句，要么是花括号中的一组语句。

The last else part handles the "none of the above" or default case where none of the other conditions is satisfied. Sometimes there is no explicit action for the default; in that case the trailing
最后的 else 部分处理"以上皆非"或默认的情况，此时其他条件都不满足。有时对默认情况没有显式动作；这时尾部的

```c
else
    statement
```

can be omitted, or it may be used for error checking to catch an "impossible" condition.
可以省略；或者也可以把它用于错误检查，以捕捉"不可能"的条件。

To illustrate a three-way decision, here is a binary search function that decides if a particular value `x` occurs in the sorted array `v`. The elements of `v` must be in increasing order. The function returns the position (a number between 0 and n-1) if `x` occurs in `v`, and -1 if not.
为了说明三路判定，下面是一个二分查找（binary search）函数，它判定某个特定值 `x` 是否出现在已排序的数组 `v` 中。`v` 的元素必须按递增顺序排列。如果 `x` 出现在 `v` 中，函数返回其位置（0 到 n-1 之间的一个数）；否则返回 -1。

Binary search first compares the input value `x` to the middle element of the array `v`. If `x` is less than the middle value, searching focuses on the lower half of the table, otherwise on the upper half. In either case, the next step is to compare `x` to the middle element of the selected half. This process of dividing the range in two continues until the value is found or the range is empty.
二分查找首先把输入值 `x` 与数组 `v` 的中间元素比较。如果 `x` 小于中间值，查找就集中在表的前半部分，否则集中在后半部分。无论哪种情况，下一步都是把 `x` 与所选那一半的中间元素比较。这种把范围一分为二的过程一直继续，直到找到该值或范围为空。

```c
/* binsearch: find x in v[0] <= v[1] <= ... <= v[n-1] */
int binsearch(int x, int v[], int n)
{
    int low, high, mid;
    low = 0;
    high = n - 1;
    while (low <= high) {
        mid = (low+high) / 2;
        if (x < v[mid])
            high = mid - 1;
        else if (x > v[mid])
            low = mid + 1;
        else /* found match */
            return mid;
    }
    return -1; /* no match */
}
```

The fundamental decision is whether `x` is less than, greater than, or equal to the middle element `v[mid]` at each step; this is a natural for else-if.
每一步的根本判定是 `x` 与中间元素 `v[mid]` 之间小于、大于还是等于的关系；这正是 else-if 的用武之地。

Exercise 3-1. Our binary search makes two tests inside the loop, when one would suffice (at the price of more tests outside.) Write a version with only one test inside the loop and measure the difference in run-time.
练习 3-1. 我们的二分查找在循环内做了两次测试，其实一次就够（代价是循环外要做更多测试）。编写一个循环内只做一次测试的版本，并测量运行时间的差异。

## 3.4 Switch

The switch statement is a multi-way decision that tests whether an expression matches one of a number of constant integer values, and branches accordingly.
switch 语句是一种多路判定，它测试一个表达式是否匹配一组常量整数值中的某一个，并据此分支。

```c
switch (expression) {
    case const-expr: statements
    case const-expr: statements
    default: statements
}
```

Each case is labeled by one or more integer-valued constants or constant expressions. If a case matches the expression value, execution starts at that case. All case expressions must be different. The case labeled default is executed if none of the other cases are satisfied. A default is optional; if it isn't there and if none of the cases match, no action at all takes place. Cases and the default clause can occur in any order.
每个 case 都由一个或多个整数值常量或常量表达式标记。如果某个 case 与表达式的值匹配，执行就从该 case 开始。所有 case 表达式必须互不相同。如果其他 case 都不满足，则执行标号为 default 的 case。default 是可选的；如果它不存在且没有 case 匹配，则什么动作也不发生。case 和 default 子句可以以任意顺序出现。

In Chapter 1 we wrote a program to count the occurrences of each digit, white space, and all other characters, using a sequence of `if ... else if ... else`. Here is the same program with a switch:
在第 1 章中，我们编写过一个统计每个数字、空白符和其他所有字符出现次数的程序，用的是 `if ... else if ... else` 序列。下面是使用 switch 的同一程序：

```c
#include <stdio.h>
main() /* count digits, white space, others */
{
    int c, i, nwhite, nother, ndigit[10];
    nwhite = nother = 0;
    for (i = 0; i < 10; i++)
        ndigit[i] = 0;
    while ((c = getchar()) != EOF) {
        switch (c) {
        case '0': case '1': case '2': case '3': case '4':
        case '5': case '6': case '7': case '8': case '9':
            ndigit[c-'0']++;
            break;
        case ' ':
        case '\n':
        case '\t':
            nwhite++;
            break;
        default:
            nother++;
            break;
        }
    }
    printf("digits =");
    for (i = 0; i < 10; i++)
        printf(" %d", ndigit[i]);
    printf(", white space = %d, other = %d\n",
        nwhite, nother);
    return 0;
}
```

The break statement causes an immediate exit from the switch. Because cases serve just as labels, after the code for one case is done, execution falls through to the next unless you take explicit action to escape. `break` and `return` are the most common ways to leave a switch. A break statement can also be used to force an immediate exit from `while`, `for`, and `do` loops, as will be discussed later in this chapter.
break 语句导致立即从 switch 中退出。由于 case 只是充当标号，在一个 case 的代码执行完后，执行会"贯穿"（fall through）到下一个 case，除非你采取显式动作退出。`break` 和 `return` 是离开 switch 的最常见方式。break 语句还可用于强制立即退出 `while`、`for` 和 `do` 循环，本章后面将会讨论。

Falling through cases is a mixed blessing. On the positive side, it allows several cases to be attached to a single action, as with the digits in this example. But it also implies that normally each case must end with a break to prevent falling through to the next. Falling through from one case to another is not robust, being prone to disintegration when the program is modified. With the exception of multiple labels for a single computation, fall-throughs should be used sparingly, and commented.
case 间的贯穿是把双刃剑。好的一面是，它允许把若干 case 关联到同一个动作上，比如本例中的数字。但它同时也意味着，通常每个 case 都必须以 break 结尾，以防止贯穿到下一个 case。从一个 case 贯穿到另一个 case 并不健壮，在程序被修改时容易出问题。除了为一个计算加多个标号的情况外，应当少用贯穿，并加上注释。

As a matter of good form, put a break after the last case (the default here) even though it's logically unnecessary. Some day when another case gets added at the end, this bit of defensive programming will save you.
按照良好的编程风格，在最后一个 case（这里是 default）之后也放一个 break，尽管它在逻辑上并无必要。将来某一天如果在末尾添加了新的 case，这一点防御性编程会帮你的大忙。

> 原来这个就是default后边的break的作用，之前一直不理解。

Exercise 3-2. Write a function `escape(s,t)` that converts characters like newline and tab into visible escape sequences like `\n` and `\t` as it copies the string `t` to `s`. Use a switch. Write a function for the other direction as well, converting escape sequences into the real characters.
练习 3-2. 编写函数 `escape(s,t)`，它在把字符串 `t` 复制到 `s` 的过程中，把换行符、制表符等字符转换为可见的转义序列（如 `\n` 和 `\t`）。使用 switch。再编写一个执行相反方向的函数，把转义序列转换为真实字符。

## 3.5 Loops - While and For

We have already encountered the while and for loops. In
我们已经遇到过 while 和 for 循环。在

```c
while (expression)
    statement
```

the expression is evaluated. If it is non-zero, statement is executed and expression is reevaluated. This cycle continues until expression becomes zero, at which point execution resumes after statement.
中，先对表达式求值。如果非零，就执行 statement，然后重新对表达式求值。这一循环反复进行，直到表达式变为零为止，此时执行从 statement 之后恢复。

The for statement
for 语句

```c
for (expr1; expr2; expr3)
    statement
```

is equivalent to
等价于

```c
expr1;
while (expr2) {
    statement
    expr3;
}
```

except for the behaviour of `continue`, which is described in Section 3.7.
除了 `continue` 的行为之外（`continue` 将在 3.7 节描述）。

Grammatically, the three components of a for loop are expressions. Most commonly, `expr1` and `expr3` are assignments or function calls and `expr2` is a relational expression. Any of the three parts can be omitted, although the semicolons must remain. If `expr1` or `expr3` is omitted, it is simply dropped from the expansion. If the test, `expr2`, is not present, it is taken as permanently true, so
从语法上讲，for 循环的三个组成部分都是表达式。最常见的情况是，`expr1` 和 `expr3` 是赋值或函数调用，而 `expr2` 是关系表达式。三个部分中的任何一个都可以省略，但分号必须保留。如果省略了 `expr1` 或 `expr3`，它只是从展开式中去掉。如果测试 `expr2` 不存在，则被当作永远为真，于是

```c
for (;;) {
    ...
}
```

is an "infinite" loop, presumably to be broken by other means, such as a `break` or `return`.
就是一个"无限"循环，大概要靠其他手段（如 `break` 或 `return`）来打破。

Whether to use while or for is largely a matter of personal preference. For example, in
用 while 还是用 for，在很大程度上是个人偏好问题。例如，在

```c
while ((c = getchar()) == ' ' || c == '\n' || c == '\t')
    ; /* skip white space characters */
```

there is no initialization or re-initialization, so the while is most natural.
中没有初始化或重新初始化，所以 while 最自然。

The for is preferable when there is a simple initialization and increment since it keeps the loop control statements close together and visible at the top of the loop. This is most obvious in
**当存在简单的初始化和增量时，for 更可取**，因为它把循环控制语句保持在紧靠一起的位置，并且在循环顶部一目了然。这一点在

```c
for (i = 0; i < n; i++)
```

which is the C idiom for processing the first n elements of an array, the analog of the Fortran DO loop or the Pascal for. The analogy is not perfect, however, since the index variable `i` retains its value when the loop terminates for any reason. Because the components of the for are arbitrary expressions, for loops are not restricted to arithmetic progressions. Nonetheless, it is bad style to force unrelated computations into the initialization and increment of a for, which are better reserved for loop control operations.
这是处理数组前 n 个元素的 C 惯用法，类似于 Fortran 的 DO 循环或 Pascal 的 for。然而，这种类比并不完美，因为当循环因任何原因终止时，下标变量 `i` 仍保留其值。由于 for 的组成部分是任意表达式，for 循环并不局限于算术级数。尽管如此，把与循环无关的计算强塞进 for 的初始化和增量中是不好的风格，这两个位置最好保留给循环控制操作。

As a larger example, here is another version of `atoi` for converting a string to its numeric equivalent. This one is slightly more general than the one in Chapter 2; it copes with optional leading white space and an optional `+` or `-` sign. (Chapter 4 shows `atof`, which does the same conversion for floating-point numbers.)
作为一个更大的例子，下面是 `atoi` 的另一个版本，用于把字符串转换为其等价的数值。这个版本比第 2 章的那个稍微更一般一些；它能处理可选的前导空白符和可选的 `+` 或 `-` 符号。（第 4 章将给出 `atof`，它对浮点数做同样的转换。）

The structure of the program reflects the form of the input:
程序的结构反映了输入的形式：

```c
skip white space, if any
get sign, if any
get integer part and convert it
```

跳过空白符（如果有）；取出符号（如果有）；取出整数部分并转换。

Each step does its part, and leaves things in a clean state for the next. The whole process terminates on the first character that could not be part of a number.
每一步都完成自己的部分，并为下一步留下一个干净的状态。整个过程在第一个不可能是数字一部分的字符处终止。
```c
#include <ctype.h>
/* atoi: convert s to integer; version 2 */
int atoi(char s[])
{
    int i, n, sign;
    for (i = 0; isspace(s[i]); i++) /* skip white space */
        ;
    sign = (s[i] == '-') ? -1 : 1;
    if (s[i] == '+' || s[i] == '-') /* skip sign */
        i++;
    for (n = 0; isdigit(s[i]); i++)
        n = 10 * n + (s[i] - '0');
    return sign * n;
}
```

The standard library provides a more elaborate function `strtol` for conversion of strings to long integers; see Section 5 of Appendix B.
标准库提供了一个更精细的函数 `strtol`，用于把字符串转换为长整数；参见附录 B 的第 5 节。

The advantages of keeping loop control centralized are even more obvious when there are several nested loops. The following function is a Shell sort for sorting an array of integers. The basic idea of this sorting algorithm, which was invented in 1959 by D. L. Shell, is that in early stages, far-apart elements are compared, rather than adjacent ones as in simpler interchange sorts. This tends to eliminate large amounts of disorder quickly, so later stages have less work to do. The interval between compared elements is gradually decreased to one, at which point the sort effectively becomes an adjacent interchange method.
当存在几层嵌套循环时，把循环控制集中在一起的优点更加明显。下面的函数是对整数数组排序的 Shell 排序（Shell sort）。这一排序算法由 D. L. Shell 于 1959 年发明，其基本思想是：在早期阶段，比较相距较远的元素，而不是像较简单的交换排序那样比较相邻的元素。这样往往能快速消除大量的无序，使得后面阶段的工作量减少。被比较元素之间的间隔逐步缩小到 1，此时排序实质上变成了相邻交换法。

```c
/* shellsort: sort v[0]...v[n-1] into increasing order */
void shellsort(int v[], int n)
{
    int gap, i, j, temp;
    for (gap = n/2; gap > 0; gap /= 2)
        for (i = gap; i < n; i++)
            for (j = i-gap; j >= 0 && v[j] > v[j+gap]; j -= gap) {
                temp = v[j];
                v[j] = v[j+gap];
                v[j+gap] = temp;
            }
}
```

There are three nested loops. The outermost controls the gap between compared elements, shrinking it from n/2 by a factor of two each pass until it becomes zero. The middle loop steps along the elements. The innermost loop compares each pair of elements that is separated by `gap` and reverses any that are out of order. Since `gap` is eventually reduced to one, all elements are eventually ordered correctly. Notice how the generality of the for makes the outer loop fit in the same form as the others, even though it is not an arithmetic progression.
这里有三个嵌套的循环。最外层控制被比较元素之间的间隔 `gap`，把它从 n/2 开始每趟缩小一半，直到变为零。中间的循环沿着元素逐个前进。最内层的循环比较每一对相隔 `gap` 的元素，并逆转任何次序不对的元素对。由于 `gap` 最终会减到 1，所有元素最终都会正确排序。注意 for 的一般性使得最外层循环也符合与其他循环相同的形式，尽管它并不是算术级数。

One final C operator is the comma `,`, which most often finds use in the for statement. A pair of expressions separated by a comma is evaluated left to right, and the type and value of the result are the type and value of the right operand. Thus in a for statement, it is possible to place multiple expressions in the various parts, for example to process two indices in parallel. This is illustrated in the function `reverse(s)`, which reverses the string `s` in place.
C 的最后一个运算符是逗号运算符 `,`，它最常在 for 语句中使用。由逗号分隔的一对表达式从左到右求值，结果的类型和值就是右操作数的类型和值。因此在 for 语句中，可以把多个表达式放在各个部分里，例如并行地处理两个下标。函数 `reverse(s)` 说明了这一点，它把字符串 `s` 就地反转。

```c
#include <string.h>
/* reverse: reverse string s in place */
void reverse(char s[])
{
    int c, i, j;
    for (i = 0, j = strlen(s)-1; i < j; i++, j--) {
        c = s[i];
        s[i] = s[j];
        s[j] = c;
    }
}
```

The commas that separate function arguments, variables in declarations, etc., are not comma operators, and do not guarantee left to right evaluation.
分隔函数参数、声明中的变量等的逗号并不是逗号运算符，也不保证从左到右求值。

Comma operators should be used sparingly. The most suitable uses are for constructs strongly related to each other, as in the for loop in reverse, and in macros where a multistep computation has to be a single expression. A comma expression might also be appropriate for the exchange of elements in reverse, where the exchange can be thought of a single operation:
逗号运算符应当少用。最适合的用法是关系紧密相关的构造，比如 reverse 中的 for 循环，以及多步计算必须成为单一表达式的宏。逗号表达式可能也适用于 reverse 中的元素交换，那里的交换可以被视为单一操作：

```c
for (i = 0, j = strlen(s)-1; i < j; i++, j--)
    c = s[i], s[i] = s[j], s[j] = c;
```

Exercise 3-3. Write a function `expand(s1,s2)` that expands shorthand notations like `a-z` in the string `s1` into the equivalent complete list `abc...xyz` in `s2`. Allow for letters of either case and digits, and be prepared to handle cases like `a-b-c` and `a-z0-9` and `-a-z`. Arrange that a leading or trailing `-` is taken literally.
练习 3-3. 编写函数 `expand(s1,s2)`，它把字符串 `s1` 中像 `a-z` 这样的简写记法展开为 `s2` 中等价的完整列表 `abc...xyz`。允许大写或小写字母以及数字，并准备好处理 `a-b-c`、`a-z0-9` 和 `-a-z` 之类的情况。规定开头或结尾的 `-` 按字面意义处理。

## 3.6 Loops - Do-While

As we discussed in Chapter 1, the while and for loops test the termination condition at the top. By contrast, the third loop in C, the do-while, tests at the bottom after making each pass through the loop body; the body is always executed at least once.
正如第 1 章所讨论的，while 和 for 循环在顶部测试终止条件。相比之下，C 的第三个循环 do-while 在每次经过循环体之后在底部进行测试；循环体总是至少执行一次。

The syntax of the do is
do 的语法是

```c
do
    statement
while (expression);
```

The statement is executed, then expression is evaluated. If it is true, statement is evaluated again, and so on. When the expression becomes false, the loop terminates. Except for the sense of the test, do-while is equivalent to the Pascal repeat-until statement.
先执行 statement，再对 expression 求值。如果为真，就再次执行 statement，如此反复。当表达式变为假时，循环终止。除了测试的含义之外，do-while 等价于 Pascal 的 repeat-until 语句。

Experience shows that do-while is much less used than while and for. Nonetheless, from time to time it is valuable, as in the following function `itoa`, which converts a number to a character string (the inverse of `atoi`). The job is slightly more complicated than might be thought at first, because the easy methods of generating the digits generate them in the wrong order. We have chosen to generate the string backwards, then reverse it.
经验表明，do-while 比 while 和 for 用得少得多。尽管如此，它有时还是很有价值的，比如下面的函数 `itoa`，它把一个数转换为字符串（`atoi` 的逆操作）。这项工作起初看比想象的稍复杂，因为生成各位数字的简便方法生成的顺序是错误的。我们选择按逆序生成字符串，然后再把它反转。

```c
/* itoa: convert n to characters in s */
void itoa(int n, char s[])
{
    int i, sign;
    if ((sign = n) < 0) /* record sign */
        n = -n;         /* make n positive */
    i = 0;
    do {                /* generate digits in reverse order */
        s[i++] = n % 10 + '0'; /* get next digit */
    } while ((n /= 10) > 0);   /* delete it */
    if (sign < 0)
        s[i++] = '-';
    s[i] = '\0';
    reverse(s);
}
```

The do-while is necessary, or at least convenient, since at least one character must be installed in the array `s`, even if `n` is zero. We also used braces around the single statement that makes up the body of the do-while, even though they are unnecessary, so the hasty reader will not mistake the while part for the beginning of a while loop.
do-while 是必要的，或者至少是方便的，因为即使 `n` 为零，也至少要往数组 `s` 中放入一个字符。我们还用花括号把组成 do-while 体的单条语句围了起来，尽管这并无必要，这是为了让匆忙的读者不至于把 while 部分误认为一个 while 循环的开始。

Exercise 3-4. In a two's complement number representation, our version of itoa does not handle the largest negative number, that is, the value of `n` equal to -(2^wordsize-1^). Explain why not. Modify it to print that value correctly, regardless of the machine on which it runs.
练习 3-4. 在二进制补码表示中，我们的 itoa 版本不能处理最大的负数，即 `n` 等于 -(2^wordsize-1^) 的情形。解释为什么不能。修改它，使它在任何机器上都能正确打印该值。

Exercise 3-5. Write the function `itob(n,s,b)` that converts the integer `n` into a base `b` character representation in the string `s`. In particular, `itob(n,s,16)` formats `s` as a hexadecimal integer in `s`.
练习 3-5. 编写函数 `itob(n,s,b)`，它把整数 `n` 转换为 `s` 中以 `b` 为基数的字符表示。特别地，`itob(n,s,16)` 把 `s` 格式化为十六进制整数。

Exercise 3-6. Write a version of itoa that accepts three arguments instead of two. The third argument is a minimum field width; the converted number must be padded with blanks on the left if necessary to make it wide enough.
练习 3-6. 编写一个接受三个参数而非两个参数的 itoa 版本。第三个参数是最小字段宽度；必要时在左边填充空格，使转换后的数足够宽。

## 3.7 Break and Continue

It is sometimes convenient to be able to exit from a loop other than by testing at the top or bottom. The break statement provides an early exit from `for`, `while`, and `do`, just as from switch. A break causes the innermost enclosing loop or switch to be exited immediately.
有时，除了在顶部或底部进行测试之外，能够从循环中退出会很方便。break 语句提供了从 `for`、`while` 和 `do` 中提前退出的能力，就像从 switch 中提前退出一样。break 使包围它的最内层循环或 switch 立即退出。

The following function, `trim`, removes trailing blanks, tabs and newlines from the end of a string, using a break to exit from a loop when the rightmost non-blank, non-tab, non-newline is found.
下面的函数 `trim` 从字符串末尾删除尾部的空格、制表符和换行符，当找到最右边的非空格、非制表符、非换行符时，用 break 退出循环。

```c
/* trim: remove trailing blanks, tabs, newlines */
int trim(char s[])
{
    int n;
    for (n = strlen(s)-1; n >= 0; n--)
        if (s[n] != ' ' && s[n] != '\t' && s[n] != '\n')
            break;
    s[n+1] = '\0';
    return n;
}
```

`strlen` returns the length of the string. The for loop starts at the end and scans backwards looking for the first character that is not a blank or tab or newline. The loop is broken when one is found, or when `n` becomes negative (that is, when the entire string has been scanned). You should verify that this is correct behavior even when the string is empty or contains only white space characters.
`strlen` 返回字符串的长度。for 循环从末尾开始向后扫描，寻找第一个不是空格、制表符或换行符的字符。当找到这样的字符，或 `n` 变为负数（即整个字符串都已扫描过）时，循环就被打破。你应该验证：即使字符串为空或只包含空白符，这也是正确的行为。

The continue statement is related to break, but less often used; it causes the next iteration of the enclosing `for`, `while`, or `do` loop to begin. In the while and do, this means that the test part is executed immediately; in the for, control passes to the increment step. The continue statement applies only to loops, not to switch. A continue inside a switch inside a loop causes the next loop iteration.
continue 语句与 break 相关，但用得较少；它使包围它的 `for`、`while` 或 `do` 循环开始下一次迭代。在 while 和 do 中，这意味着立即执行测试部分；在 for 中，控制转移到增量步。continue 语句只作用于循环，不作用于 switch。循环内 switch 中的 continue 会导致下一次循环迭代。

As an example, this fragment processes only the non-negative elements in the array `a`; negative values are skipped.
举个例子，下面这个片段只处理数组 `a` 中的非负元素；负值被跳过。

```c
for (i = 0; i < n; i++)
    if (a[i] < 0) /* skip negative elements */
        continue;
    ... /* do positive elements */
```

The continue statement is often used when the part of the loop that follows is complicated, so that reversing a test and indenting another level would nest the program too deeply.
当循环中其后的部分很复杂，以致于反转测试并多缩进一层会使程序嵌套太深时，经常使用 continue 语句。

Exercise 3-4. In a two's complement number representation, our version of itoa does not handle the largest negative number, that is, the value of `n` equal to -(2^wordsize-1^). Explain why not. Modify it to print that value correctly, regardless of the machine on which it runs.
练习 3-4. 在二进制补码表示中，我们的 itoa 版本不能处理最大的负数，即 `n` 等于 -(2^wordsize-1^) 的情形。解释为什么不能。修改它，使它在任何机器上都能正确打印该值。

This organization is handy if the error-handling code is non-trivial, and if errors can occur in several places.
如果错误处理代码并不简单，而且错误可能发生在好几个地方，这种组织方式就很方便。

A label has the same form as a variable name, and is followed by a colon. It can be attached to any statement in the same function as the goto. The scope of a label is the entire function.
标号的形式与变量名相同，后面跟一个冒号。它可以附加到与 goto 位于同一个函数中的任何语句上。标号的作用域是整个函数。

As another example, consider the problem of determining whether two arrays `a` and `b` have an element in common. One possibility is
作为另一个例子，考虑判定两个数组 `a` 和 `b` 是否有共同元素的问题。一种可能是

```c
for (i = 0; i < n; i++)
    for (j = 0; j < m; j++)
        if (a[i] == b[j])
            goto found;
/* didn't find any common element */
...
found:
/* got one: a[i] == b[j] */
```
Code involving a goto can always be written without one, though perhaps at the price of some repeated tests or an extra variable. For example, the array search becomes
包含 goto 的代码总是可以改写成不含 goto 的形式，尽管可能要付出一些重复测试或一个额外变量的代价。例如，上述数组搜索可以改写成

```c
found = 0;
for (i = 0; i < n && !found; i++)
    for (j = 0; j < m && !found; j++)
        if (a[i] == b[j])
            found = 1;
if (found)
    /* got one: a[i-1] == b[j-1] */
    ...
else
    /* didn't find any common element */
    ...
```

With a few exceptions like those cited here, code that relies on goto statements is generally harder to understand and to maintain than code without gotos. Although we are not dogmatic about the matter, it does seem that goto statements should be used rarely, if at all.
除了这里引用的少数例外，依赖 goto 语句的代码通常比不含 goto 的代码更难理解和维护。虽然我们在这个问题上不持教条态度，但 goto 语句看来确实应该尽量少用，如果非用不可的话。
