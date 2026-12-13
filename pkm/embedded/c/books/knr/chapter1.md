---
title: K&R C Chapter 1
tags:
  - book
date: 2026-12-09
comment: 完成！
---


# Chapter 1 - A Tutorial Introduction

Let us begin with a quick introduction in C. Our aim is to show the essential elements of the language in real programs, but without getting bogged down in details, rules, and exceptions. At this point, we are not trying to be complete or even precise (save that the examples are meant to be correct). We want to get you as quickly as possible to the point where you can write useful programs, and to do that we have to concentrate on the basics: variables and constants, arithmetic, control flow, functions, and the rudiments of input and output. We are intentionally leaving out of this chapter features of C that are important for writing bigger programs. These include pointers, structures, most of C's rich set of operators, several controlflow statements, and the standard library. 
让我们从对C语言的快速入门开始。我们的目标是在真实的程序中展示该语言的基本要素，同时避免陷入细节、规则和例外情况的泥沼。在此，我们并不试图做到全面甚至精确（除了确保示例是正确的之外）。我们希望能尽快让您达到可以编写实用程序的程度，为此我们必须集中精力于基础内容：**变量与常量、算术运算、控制流、函数，以及输入输出的基本知识**。本章有意略过了C语言中对于编写较大程序很重要的特性，包括**指针、结构、C语言丰富的运算符中的大部分、几种控制流语句以及标准库**。

This approach and its drawbacks. Most notable is that the complete story on any particular feature is not found here, and the tutorial, by being brief, may also be misleading. And because the examples do not use the full power of C, they are not as concise and elegant as they might be. We have tried to minimize these effects, but be warned. Another drawback is that later chapters will necessarily repeat some of this chapter. We hope that the repetition will help you more than it annoys. 
这种方法的优点及其不足之处。最值得注意的是，任何特定特性的完整说明都不在这里，而且教程由于篇幅简短，也可能产生误导。此外，因为示例并未使用C语言的全部功能，所以它们可能不够简洁和优雅。我们已尽力减少这些影响，但请务必注意。另一个不足之处是，后面的章节必然会重复本章的一些内容。我们希望这种重复对您有所帮助，而不是令您厌烦。

In any case, experienced programmers should be able to extrapolate from the material in this chapter to their own programming needs. Beginners should supplement it by writing small, similar programs of their own. Both groups can use it as a framework on which to hang the more detailed descriptions that begin in Chapter 2. 
无论如何，有经验的程序员应该能够从本章的内容中推演出满足自身编程需求的方法。初学者则应通过编写自己的小型类似程序来加以补充。这两类读者都可以将其作为框架，用以承载从第2章开始的更详细的描述。

## 1.1 Getting Started

The only way to learn a new programming language is by writing programs in it. The first program to write is the same for all languages: 
学习一门新编程语言的唯一方法就是用该语言编写程序。要编写的第一个程序，在所有语言中都是一样的：

This is a big hurdle; to leap over it you have to be able to create the program text somewhere, compile it successfully, load it, run it, and find out where your output went. With these mechanical details mastered, everything else is comparatively easy. 
这是一个很大的障碍；要跨越它，您必须能够在某处创建程序文本、成功编译、加载、运行，并找到输出的去向。一旦掌握了这些机械性的细节，其他一切就相对容易了。

In C, the program to print"hello, world" is：
在C语言中，打印`hello, world`的程序是：

```c
#include <stdio.h>
main()
{
    printf("hello, world\n");
} 
```

Just how to run this program depends on the system you are using. As a specific example, on the UNIX operating system you must create the program in a file whose name ends in".c", such as hello.c, then compile it with the command 
运行这个程序的具体方式取决于您所使用的系统。举一个具体的例子，在UNIX操作系统上，您必须将程序创建在一个以`.c`结尾的文件中，例如 `hello.c`，然后用以下命令进行编译：

```bash
cc hello.c 
```

If you haven't botched anything, such as omitting a character or misspelling something, the compilation will proceed silently, and make an executable file called a.out. If you run a.out by typing the command 
如果您没有出任何差错，比如遗漏了某个字符或拼写错误，编译过程将会安静地进行，并生成一个名为 `a.out` 的可执行文件。如果您通过键入以下命令来运行 `a.out`：

```bash
./a.out
```

it will print 

```txt
hello, world 
```

On other systems, the rules will be different; check with a local expert. 
在其他系统上，规则会有所不同；请咨询当地的专家。

Now, for some explanations about the program itself. A C program, whatever its size, consists of functions and variables. A function contains statements that specify the computing operations to be done, and variables store values used during the computation. C functions are like the subroutines and functions in Fortran or the procedures and functions of Pascal. Our example is a function named main. Normally you are at liberty to give functions whatever names you like, but"main" is special - your program begins executing at the beginning of main. This means that every program must have a main somewhere. 
现在，对程序本身做一些解释。**C语言程序，无论其规模大小，都由函数和变量组成**。函数包含用于指定要执行的计算操作的语句，而变量则存储计算过程中使用的值。C语言中的函数类似于Fortran中的子例程和函数，或Pascal中的过程和函数。我们的示例是一个名为`main`的函数。通常，您可以随意为函数起任何名字，但`main`是特殊的——您的程序是从`main`函数的开头开始执行的。这意味着每个程序都必须在某个地方有一个`main`函数。

main will usually call other functions to help perform its job, some that you wrote, and others from libraries that are provided for you. The first line of the program, 
`main` 通常会调用其他函数来帮助完成其工作，有些是您自己编写的，有些则是从为您提供的库中调用的。程序的第一行，

```c
#include <stdio.h> 
```

tells the compiler to include information about the standard input/output library; the line appears at the beginning of many C source files. The standard library is described in Chapter 7 and Appendix B. 
告诉编译器包含关于标准输入输出库的信息；这一行出现在许多C源文件的开头。标准库在第7章和附录B中描述。

One method of communicating data between functions is for the calling function to provide a list of values, called arguments, to the function it calls. The parentheses after the function name surround the argument list. In this example, main is defined to be a function that expects no arguments, which is indicated by the empty list ( ). 
函数之间通信的一种方法是，调用函数向被调用函数提供一个值列表，这些值称为参数。函数名后面的括号包围着参数列表。在这个例子中，`main` 被定义为一个不需要任何参数的函数，这由空列表 `( )` 表示。

```c
#include <stdio.h> //include information about standard library
main() //define a function called main that received no argument values
{
    printf("hello, world\n"); 
    // statements of main are enclosed in braces
    //main calls library function printf
    //to print this sequence of characters
    //\n represents the newline character
}
//The first C program 
```

The statements of a function are enclosed in braces { }. The function main contains only one statement, 
函数的语句用花括号 `{ }` 括起来。函数 `main` 只包含一条语句，

```c
printf("hello, world\n");
```

A function is called by naming it, followed by a parenthesized list of arguments, so this calls the function printf with the argument "hello, world\n". printf is a library function that prints output, in this case the string of characters between the quotes. 
通过指定函数名并后跟括号括起来的参数列表来调用函数，因此这里以参数 `"hello, world\n"` 调用 `printf` 函数。`printf` 是一个用于打印输出的库函数，在本例中它打印引号之间的字符串。

A sequence of characters in double quotes, like "hello, world\n", is called a character string or string constant. For the moment our only use of character strings will be as arguments for printf and other functions. 
双引号中的字符序列，如`"hello, world\n"`，称为字符串或字符串常量。目前我们对字符串的唯一用途是作为`printf`和其他函数的参数。

The sequence \n in the string is C notation for the newline character, which when printed advances the output to the left margin on the next line. If you leave out the \n (a worthwhile experiment), you will find that there is no line advance after the output is printed. You must use \n to include a newline character in the printf argument; if you try something like 
字符串中的`\n`序列是C语言中表示换行符的记号，打印时会将输出位置移到下一行的左边界。如果省略`\n`（这是一个值得尝试的实验），你会发现打印输出后没有换行。必须在`printf`的参数中使用`\n`来包含换行符；如果你尝试类似


```c
printf("hello, world");
// the C compiler will produce an error message. 
```

printf never supplies a newline character automatically, so several calls may be used to build up an output line in stages. Our first program could just as well have been written 
`printf`从不自动提供换行符，因此可以使用多次调用来分阶段构建一行输出。我们的第一个程序也可以写成

```c
#include <stdio.h>

main()
{
    printf("hello, ");
    printf("world");
    printf("\n");
}
```

to produce identical output. 
来创建相同的输出。

Notice that \n represents only a single character. An escape sequence like \n provides a general and extensible mechanism for representing hard-to-type or invisible characters. Among the others that C provides are \t for tab, \b for backspace, \" for the double quote and \\ for the backslash itself. There is a complete list in Section 2.3 
注意，`\n`只代表一个字符。像`\n`这样的转义序列提供了一种通用且可扩展的机制，用于表示难以输入或不可见的字符。C语言提供的其他转义序列包括`\t`（制表符）、`\b`（退格符）、`\"`（双引号）和`\\`（反斜杠本身）。完整列表见第2.3节。

Exercise 1-1. Run the"hello, world" program on your system. Experiment with leaving out parts of the program, to see what error messages you get. 
练习1-1. 在您的系统上运行“hello, world”程序。尝试去掉程序中的某些部分，看看会得到什么错误信息。

Exercise 1-2. Experiment to find out what happens when prints's argument string contains \c, where c is some character not listed above. 
练习1-2. 实验当`printf`的参数字符串中包含`\c`（其中`c`是上面未列出的某个字符）时，会发生什么情况。

## 1.2 Variables and Arithmetic Expressions

The next program uses the formula C=(5/9)( F-32) to print the following table of Fahrenheit temperatures and their centigrade or Celsius equivalents: 
下一个程序使用公式 $C=(5/9)(F-32)$ 来打印华氏温度及其对应的摄氏温度对照表：

```txt
0       -17
20      -6
40      4
60      15
80      26
100     37
120     48
140     60
160     71
180     82
200     93
220     104
240     115
260     126
280     137
300     148
```

The program itself still consists of the definition of a single function named main. It is longer than the one that printed"hello, world", but not complicated. It introduces several new ideas, including comments, declarations, variables, arithmetic expressions, loops , and formatted output. 
程序本身仍然只包含一个名为`main`的函数的定义。它比那个打印“hello, world”的程序要长一些，但并不复杂。它引入了几个新概念，包括注释、声明、变量、算术表达式、循环和格式化输出。

```c
#include <stdio.h>

/* print Fahrenheit-Celsius table
    for fahr = 0, 20, ..., 300 */
main()
{
    int fahr, celsius;
    int lower, upper, step;

    lower = 0;    /* lower limit of temperature scale */
    upper = 300;    /* upper limit */
    step = 20;    /* step size */

    fahr = lower;
    while (fahr <= upper) {
        celsius = 5 * (fahr - 32) / 9;
        printf("%d\t%d\n", fahr, celsius);
        fahr = fahr + step;
    }
}
```

The two lines
这两行

```c
/* print Fahrenheit-Celsius table
    for fahr = 0, 20, ..., 300 */ 
```

are a comment, which in this case explains briefly what the program does. Any characters between `/*` and `*/` are ignored by the compiler; they may be used freely to make a program easier to understand. Comments may appear anywhere where a blank, tab or newline can. 
是注释，在本例中简要说明了程序的功能。`/*`和`*/`之间的任何字符都会被编译器忽略；它们可以自由使用，以使程序更易于理解。注释可以出现在任何可以出现空格、制表符或换行符的地方。

In C, all variables must be declared before they are used, usually at the beginning of the function before any executable statements. A declaration announces the properties of variables; it consists of a name and a list of variables, such as 
在C语言中，所有变量在使用之前都必须先声明，通常是在函数的开头、任何可执行语句之前。声明用于说明变量的属性；它由一个类型名和一个变量列表组成，例如：

The type int means that the variables listed are integers; by contrast with float, which means floating point, i.e., numbers that may have a fractional part. The range of both int and float depends on the machine you are using; 16-bits ints, which lie between -32768 and +32767, are common, as are 32-bit ints. A float number is typically a 32-bit quantity, with at least six significant digits and magnitude generally between about 10<sup>-38</sup> and 10<sup>38</sup>. 
类型 `int` 表示所列出的变量是整型；与之相对的是 `float`，表示浮点数，即可能带有小数部分的数。`int` 和 `float` 的取值范围都取决于你所使用的机器；16位的 `int` 型通常介于 -32768 到 +32767 之间，32位的 `int` 型也很常见。`float` 型数通常是一个32位的量，至少具有6位有效数字，其数量级一般在大约 10⁻³⁸ 到 10³⁸ 之间。

C provides several other data types besides int and float, including: 
C语言除了 `int` 和 `float` 之外，还提供了其他几种数据类型，包括：

<table><tr><td>char</td><td>character - a single byte</td></tr><tr><td>short</td><td>short integer</td></tr><tr><td>long</td><td>long integer</td></tr><tr><td>double</td><td>double-precision floating point</td></tr></table>

The size of these objects is also machine-dependent. There are also arrays, structures and unions of these basic types, pointers to them, and functions that return them, all of which we will meet in due course. 
这些对象的大小也是依赖于机器的。此外，还有这些基本类型的数组、结构体和联合体，指向它们的指针，以及返回它们的函数，所有这些我们都会在适当的时候介绍到。

Computation in the temperature conversion program begins with the assignment statements 
温度转换程序中的计算从赋值语句开始。

```c
lower = 0;
upper = 300;
step = 20; 
```

which set the variables to their initial values. Individual statements are terminated by semicolons. 
这些赋值语句将变量设置为它们的初始值。每条单独的语句以分号结束。

Each line of the table is computed the same way, so we use a loop that repeats once per output line; this is the purpose of the while loop 
表格中的每一行都以相同的方式计算，因此我们使用一个循环，每输出一行就重复执行一次；这就是 `while` 循环的用途。

```c
while (fahr <= upper) {
    ...
} 
```

The while loop operates as follows: The condition in parentheses is tested. If it is true (fahr is less than or equal to upper), the body of the loop (the three statements enclosed in braces) is executed. Then the condition is re-tested, and if true, the body is executed again. When the test becomes false (fahr exceeds upper) the loop ends, and execution continues at the statement that follows the loop. There are no further statements in this program, so it terminates. 
`while` 循环的操作方式如下：首先测试圆括号中的条件。如果条件为真（即 `fahr` 小于或等于 `upper`），则执行循环体（花括号中的三条语句）。然后再次测试条件，如果仍为真，则再次执行循环体。当测试结果为假时（即 `fahr` 超过 `upper`），循环结束，程序继续执行循环之后的下一条语句。在此程序中，后面没有其他语句，因此程序终止。

The body of a while can be one or more statements enclosed in braces, as in the temperature converter, or a single statement without braces, as in 
`while` 循环的循环体可以是用花括号括起来的一条或多条语句（如温度转换程序中的那样），也可以是单独一条不带花括号的语句（如下例所示）：

```c
while (i < j)
    i = 2 * i; 
```

In either case, wecwill always indent the statements controlled by the while by one tab stop (which we have shown as four spaces) so you can see at a glance which statements are inside the loop. The indentation emphasizes the logical structure of the program. Although C compilers do not care about how a program looks, proper indentation and spacing are critical in making programs easy for people to read. We recommend writing only one statement per line, and using blanks around operators to clarify grouping. The position of braces is less important, although people hold passionate beliefs. We have chosen one of several popular styles. Pick a style that suits you, then use it consistently. 
无论采用哪种方式，我们都会将 `while` 控制的语句**缩进一个制表位（我们在这里用四个空格表示）**，这样你一眼就能看出哪些语句属于循环内部。缩进能够突出程序的逻辑结构。虽然C编译器并不关心程序的外观，但恰当的缩进和间距**对于编写易于阅读的程序至关重要**。我们建议每行只写一条语句，并在运算符周围使用空格来明确分组。花括号的位置虽然不那么重要，但人们对此有着强烈的个人偏好。我们在这里选用了一种较为流行的风格。你可以选择一种适合你自己的风格，然后始终如一地使用它。

Most of the work gets done in the body of the loop. The Celsius temperature is computed and assigned to the variable celsius by the statement 
循环体内部完成了大部分工作。摄氏温度通过以下语句计算并赋值给变量 `celsius`：

```c
celsius = 5 * (fahr - 32) / 9;
```

The reason for multiplying by 5 and dividing by 9 instead of just multiplying by 5/9 is that in C, as in many other languages, integer division truncates: any fractional part is discarded. Since 5 and 9 are integers. 5/9 would be truncated to zero and so all the Celsius temperatures would be reported as zero. 
之所以先乘以5再除以9，而不是直接乘以5/9，是因为在C语言（以及许多其他语言）中，整数除法会截断：任何小数部分都会被丢弃。由于5和9都是整数，5/9的结果会被截断为0，这样所有摄氏温度都会被报告为0。

> 所以书里这么做的原因恰恰是：**正因为全是整数，才必须小心运算顺序，否则会被 `5/9 = 0` 坑惨**。这也算是给你提前打的预防针——C 不会自动帮你把整数运算“升级”成小数运算，一切都要自己心里有数。(这里是为了演示的必要，后边就变成浮点数了)

This example also shows a bit more of how printf works. printf is a general-purpose output formatting function, which we will describe in detail in Chapter 7. Its first argument is a string of characters to be printed, with each % indicating where one of the other (second, third, ...) arguments is to be substituted, and in what form it is to be printed. For instance, %d specifies an integer argument, so the statement 
这个例子还展示了 `printf` 更多的用法。`printf` 是一个通用的输出格式化函数，我们将在第7章中详细描述。它的第一个参数是一个待打印的字符串，其中的每个 `%` 表示其他（第二个、第三个……）参数中的一个将在何处被替换，以及以何种形式打印。例如，`%d` 指定一个整型参数，因此语句：

```c
printf("%d\t%d\n", fahr, celsius);
```

causes the values of the two integers fahr and celsius to be printed, with a tab (\t) between them. 
使两个整数 `fahr` 和 `celsius` 的值被打印出来，并在它们之间带有一个制表符（`\t`）。

Each % construction in the first argument of printf is paired with the corresponding second argument, third argument, etc.; they must match up properly by number and type, or you will get wrong answers. 
`printf` 的第一个参数中的每个 `%` 构造都与相应的第二个参数、第三个参数等配对；它们在数量和类型上必须正确匹配，否则会得到错误的结果。

By the way, printf is not part of the C language; there is no input or output defined in C itself. printf is just a useful function from the standard library of functions that are normally accessible to C programs. The behaviour of printf is defined in the ANSI standard, however, so its properties should be the same with any compiler and library that conforms to the standard. 
顺便说一句，`printf` 并不是 C 语言的一部分；C 语言本身并没有定义任何输入或输出。`printf` 只是标准函数库中一个有用的函数，这些函数通常可供 C 程序使用。然而，`printf` 的行为在 ANSI 标准中有所定义，因此其属性在任何符合标准的编译器和库中都应该是相同的。

In order to concentrate on C itself, we don't talk much about input and output until chapter 7. In particular, we will defer formatted input until then. If you have to input numbers, read the discussion of the function scanf in Section 7.4. scanf is like printf, except that it reads input instead of writing output. 
为了集中精力讨论C语言本身，我们在第7章之前不会过多讨论输入和输出。特别是，我们将把格式化输入的讨论推迟到那时。如果您需要输入数字，请阅读第7.4节中关于`scanf`函数的讨论。`scanf`与`printf`类似，不同之处在于它读取输入而不是写入输出。

There are a couple of problems with the temperature conversion program. The simpler one is that the output isn't very pretty because the numbers are not right-justified. That's easy to fix; if we augment each %d in the printf statement with a width, the numbers printed will be right-justified in their fields. For instance, we might say 
温度转换程序存在几个问题。较简单的一个是输出不够美观，因为数字没有右对齐。这很容易修复；如果在`printf`语句中的每个`%d`上加上宽度指定，打印出的数字就会在其字段内右对齐。例如，我们可以写成

```c
printf("%3d %6d\n", fahr, celsius); 
```

to print the first number of each line in a field three digits wide, and the second in a field six digits wide, like this: 
将每行的第一个数字打印在宽度为3的字段中，第二个数字打印在宽度为6的字段中，如下所示：

```txt
0       -17
20      -6
40      4
60      15
80      26
100     37
120     48
140     60
160     71
180     82
200     93
220     104
240     115
260     126
280     137
300     148
```

The more serious problem is that because we have used integer arithmetic, the Celsius temperatures are not very accurate; for instance, 0 F is actually about -17.8 C, not -17. To get more accurate answers, we should use floating-point arithmetic instead of integer. This requires some changes in the program. Here is the second version: 
更严重的问题是，由于我们使用了整数算术，摄氏温度不够精确；例如，0华氏度实际上大约为-17.8摄氏度，而不是-17。为了得到更精确的答案，我们应该使用浮点算术而不是整数。这需要对程序进行一些修改。这是第二个版本：

```c
#include <stdio.h>

/* print Fahrenheit-Celsius table
    for fahr = 0, 20, ..., 300; floating-point version */
main()
{
    float fahr, celsius;
    float lower, upper, step;

    lower = 0;    /* lower limit of temperatuire scale */
    upper = 300;    /* upper limit */
    step = 20;    /* step size */

    fahr = lower;
    while (fahr <= upper) {
    celsius = (5.0/9.0) * (fahr - 32.0);
    printf("%3.0f %6.1f\n", fahr, celsius);
    fahr = fahr + step;
    }
} 
```

```txt
  0  -17.8
 20   -6.7
 40    4.4
 60   15.6
 80   26.7
100   37.8
120   48.9
140   60.0
160   71.1
180   82.2
200   93.3
220  104.4
240  115.6
260  126.7
280  137.8
300  148.9
```

This is much the same as before, except that fahr and celsius are declared to be float and the formula for conversion is written in a more natural way. We were unable to use 5/9 in the previous version because integer division would truncate it to zero. A decimal point in a constant indicates that it is floating point, however, so 5.0/9.0 is not truncated because it is the ratio of two floating-point values. 
这与之前大体相同，不同之处在于`fahr`和`celsius`被声明为`float`类型，并且转换公式以更自然的方式书写。我们在之前的版本中无法使用`5/9`，因为整数除法会将其截断为零。然而，常量中的小数点表示它是浮点数，因此`5.0/9.0`不会被截断，因为它是两个浮点值的比值。

If an arithmetic operator has integer operands, an integer operation is performed. If an arithmetic operator has one floating-point operand and one integer operand, however, the integer will be converted to floating point before the operation is done. If we had written (fahr-32), the 32 would be automatically converted to floating point. Nevertheless, writing floating-point constants with explicit decimal points even when they have integral values emphasizes their floating-point nature for human readers. 
如果算术运算符的操作数都是整数，则执行整数运算。但是，如果算术运算符有一个浮点操作数和一个整数操作数，则在运算之前会将整数转换为浮点数。如果我们写成`(fahr-32)`，`32`会被自动转换为浮点数。尽管如此，即使浮点常量具有整数值，也显式地写出小数点，这有助于向人类读者强调它们的浮点性质。

The detailed rules for when integers are converted to floating point are in Chapter 2. For now, notice that the assignment 
整数何时转换为浮点数的详细规则在第2章中。现在，请注意该赋值语句。

```c
fahr = lower;
```

and the test
以及测试

```c
while (fahr <= upper)
```

also work in the natural way - the int is converted to float before the operation is done. 
仍然正常运行，在操作完成前，`-`从`int`换成`float`。

The printf conversion specification %3.0f says that a floating-point number (here fahr) is to be printed at least three characters wide, with no decimal point and no fraction digits. %6.1f describes another number (celsius) that is to be printed at least six characters wide, with 1 digit after the decimal point. The output looks like this: 
`printf`的转换规范`%3.0f`表示一个浮点数（此处为`fahr`）至少要打印三个字符宽，不带小数点和小数部分。`%6.1f`描述另一个数字（`celsius`），它至少要打印**六个字符宽**，**小数点后带1位数字**。输出如下所示：

```c
0 -17.8
20 -6.7
40 4.4
... 
```

Width and precision may be omitted from a specification: %6f says that the number is to be at least six characters wide; %.2f specifies two characters after the decimal point, but the width is not constrained; and %f merely says to print the number as floating point. 
宽度和精度可以在规范中省略：`%6f`表示数字至少为六个字符宽；`%.2f`指定小数点后两位，但宽度不受限制；而`%f`仅表示以浮点数形式打印该数字。

| 格式      | 说明                                                                 | 中文翻译                     |
| ------- | ------------------------------------------------------------------ | ------------------------ |
| `%d`    | print as decimal integer                                           | 按十进制整数打印                 |
| `%6d`   | print as decimal integer, at least 6 characters wide               | 按十进制整数打印，宽度至少 6 个字符      |
| `%f`    | print as floating point                                            | 按浮点数打印                   |
| `%6f`   | print as floating point, at least 6 characters wide                | 按浮点数打印，宽度至少 6 个字符        |
| `%.2f`  | print as floating point, 2 characters after decimal point          | 按浮点数打印，小数点后保留 2 位        |
| `%6.2f` | print as floating point, at least 6 wide and 2 after decimal point | 按浮点数打印，宽度至少 6，小数点后保留 2 位 |

Among others, printf also recognizes `%o` for octal, `%x` for hexadecimal, `%c` for character, `%s` for character string and `%%` for itself. 
`printf`还识别`%o`用于八进制，`%x`用于十六进制，`%c`用于字符，`%s`用于字符串，以及`%%`用于输出百分号本身。

Exercise 1-3. Modify the temperature conversion program to print a heading above the table. 
练习1-3. 修改温度转换程序，在表格上方打印一个表头。

Exercise 1-4. Write a program to print the corresponding Celsius to Fahrenheit table. 
练习1-4. 编写一个程序，打印相应的摄氏温度转华氏温度对照表。

## 1.3 The for statement

There are plenty of different ways to write a program for a particular task. Let's try a variation on the temperature converter. 
针对特定任务，编写程序的方式有很多种。让我们尝试对温度转换程序做一个变体。

```c
#include <stdio.h>

/* print Fahrenheit-Celsius table */
main()
{
    int fahr;

    for (fahr = 0; fahr <= 300; fahr = fahr + 20)
    printf("%3d %6.1f\n", fahr, (5.0/9.0)*(fahr-32));
} 
```

This produces the same answers, but it certainly looks different. One major change is the elimination of most of the variables; only fahr remains, and we have made it an int. The lower and upper limits and the step size appear only as constants in the for statement, itself a new construction, and the expression that computes the Celsius temperature now appears as the third argument of printf instead of a separate assignment statement. 
这会得出相同的答案，但看起来确实不同。一个主要的变化是消除了大部分变量；只剩下`fahr`，并且我们将其声明为`int`类型。下限、上限和步长仅以常量的形式出现在`for`语句中，而`for`语句本身是一个新结构；计算摄氏温度的表达式现在作为`printf`的第三个参数出现，而不是单独的赋值语句。

This last change is an instance of a general rule - in any context where it is permissible to use the value of some type, you can use a more complicated expression of that type. Since the third argument of printf must be a floating-point value to match the %6.1f, any floatingpoint expression can occur here. 
这最后一项改变是一个通用规则的实例——在任何允许使用某类型值的上下文中，都可以使用该类型的更复杂的表达式。由于`printf`的第三个参数必须是一个浮点值以匹配`%6.1f`，因此这里可以出现任何浮点表达式。

The for statement is a loop, a generalization of the while. If you compare it to the earlier while, its operation should be clear. Within the parentheses, there are three parts, separated by semicolons. The first part, the initialization 
`for`语句是一种循环，是`while`的推广。如果你将其与之前的`while`进行比较，它的操作应该很清楚。在括号内，有三个部分，由分号分隔。第一部分是初始化部分。

```c
fahr = 0 
```

is done once, before the loop proper is entered. The second part is the test or condition that controls the loop: 
在进入循环体之前执行一次。第二部分是控制循环的测试或条件：

```c
fahr <= 300 
```

This condition is evaluated; if it is true, the body of the loop (here a single ptintf) is executed. Then the increment step 
对该条件进行求值；如果为真，则执行循环体（此处为单个`printf`）。然后执行增量步长

```c
fahr = fahr + 20 
```

is executed, and the condition re-evaluated. The loop terminates if the condition has become false. As with the while, the body of the loop can be a single statement or a group of statements enclosed in braces. The initialization, condition and increment can be any expressions. 
被执行，然后条件被重新求值。如果条件变为假，则循环终止。与`while`一样，循环体可以是单个语句，也可以是用花括号括起来的语句组。初始化、条件和增量可以是任何表达式。

The choice between while and for is arbitrary, based on which seems clearer. The for is usually appropriate for loops in which the initialization and increment are single statements and logically related, since it is more compact than while and it keeps the loop control statements together in one place. 
在`while`和`for`之间进行选择是随意的，主要基于哪个看起来更清晰。`for`通常适用于初始化和增量是单个语句且在逻辑上相关的循环，因为它比`while`更紧凑，并且将循环控制语句集中在一处。

Exercise 1-5. Modify the temperature conversion program to print the table in reverse order, that is, from 300 degrees to 0. 
练习1-5. 修改温度转换程序，以逆序打印表格，即从300度到0度。

## 1.4 Symbolic Constants

A final observation before we leave temperature conversion forever. It's bad practice to bury"magic numbers" like 300 and 20 in a program; they convey little information to someone who might have to read the program later, and they are hard to change in a systematic way. One way to deal with magic numbers is to give them meaningful names. A #define line defines a symbolic name or symbolic constant to be a particular string of characters: 
在我们永远告别温度转换之前，最后提一点。在程序中埋藏像300和20这样的“魔数”是不良实践；它们对以后可能需要阅读程序的人传达的信息很少，而且难以系统地进行更改。处理魔数的一种方法是为它们赋予有意义的名称。`#define`行将一个符号名称或符号常量定义为一个特定的字符串：

`#define name replacement list`
（`#define` 名字 替换列表）

Thereafter, any occurrence of name (not in quotes and not part of another name) will be replaced by the corresponding replacement text. The name has the same form as a variable name: a sequence of letters and digits that begins with a letter. The replacement text can be any sequence of characters; it is not limited to numbers. 
此后，任何出现的`name`（不在引号内，也不是另一个名称的一部分）都将被**相应的替换文本所替换**。该名称的形式与变量名相同：以字母开头的字母和数字序列。**替换文本可以是任何字符序列；它不仅限于数字。**

```c
#include <stdio.h>

#define LOWER 0    /* lower limit of table */
#define UPPER 300    /* upper limit */
#define STEP 20    /* step size */

/* print Fahrenheit-Celsius table */
main()
{
    int fahr;

    for (fahr = LOWER; fahr <= UPPER; fahr = fahr + STEP)
    printf("%3d %6.1f\n", fahr, (5.0/9.0)*(fahr-32));
} 
```

The quantities LOWER, UPPER and STEP are symbolic constants, not variables, so they do not appear in declarations. Symbolic constant names are conventionally written in upper case so they can ber readily distinguished from lower case variable names. Notice that there is no semicolon at the end of a #define line. 
`LOWER`、`UPPER`和`STEP`是符号常量，而不是变量，因此它们不会出现在声明中。符号常量名称通常用大写字母书写，以便于与小写变量名区分开来。注意`#define`行的末尾没有分号。

> - **学 K&R 期间**：书里用 `#define` 你就跟着用，这是 1988 年的惯用法，也是很多老代码的风格，必须认识
> - **写自己的现代 C 代码**：普通数值常量优先 `const`；需要数组大小、case 标签或条件编译时用 `#define`
> - **一个常见坑**：`#define` 后面千万别加分号——书里特意强调了这一点。加了的话：
> ```c
> - #define LOWER 0;    /* 错误！ */
> - int a = LOWER;         /* 展开成 int a = 0;; 多了个空语句 */
> - int b = LOWER + 1;  /* 展开成 int b = 0; + 1; 直接编译错误 */
> ```
> 因为是文本替换，这个分号会原样带进去，报错信息还会指到莫名其妙的位置。

## 1.5 Character Input and Output

We are going to consider a family of related programs for processing character data. You will find that many programs are just expanded versions of the prototypes that we discuss here. 
我们将考虑一系列用于处理字符数据的相关程序。你会发现许多程序只是我们在此讨论的原型程序的扩展版本。

The model of input and output supported by the standard library is very simple. Text input or output, regardless of where it originates or where it goes to, is dealt with as streams of characters. A text stream is a sequence of characters divided into lines; each line consists of zero or more characters followed by a newline character. It is the responsibility of the library to make each input or output stream confirm this model; the C programmer using the library need not worry about how lines are represented outside the program. 
标准库所支持的输入输出模型非常简单。文本输入或输出，无论其来源或去向何处，都被作为字符流来处理。文本流是一个被划分为若干行的字符序列；每行由零个或多个字符后跟一个换行符组成。使每个输入或输出流符合这一模型是库的责任；使用该库的C程序员无需担心程序外部如何表示行。

The standard library provides several functions for reading or writing one character at a time, of which getchar and putchar are the simplest. Each time it is called, getchar reads the next input character from a text stream and returns that as its value. That is, after 
标准库提供了若干一次读取或写入一个字符的函数，其中 `getchar` 和 `putchar` 是最简单的。每次调用 `getchar` 时，它都会从文本流中读取下一个输入字符，并将其作为返回值返回。也就是说，在执行了之后

```c
c = getchar();
```

the variable c contains the next character of input. The characters normally come from the keyboard; input from files is discussed in Chapter 7 
变量 `c` 中就保存了下一个输入字符。这些字符通常来自键盘；从文件输入的内容将在第7章讨论。

The function putchar prints a character each time it is called: 
函数 `putchar` 每次被调用时打印一个字符：

```c
putchar(c);
```

prints the contents of the integer variable c as a character, usually on the screen. Calls to putchar and printf may be interleaved; the output will appear in the order in which the calls are made. 
它把整型变量 `c` 的内容作为一个字符打印出来，通常显示在屏幕上。对 `putchar` 和 `printf` 的调用可以交替进行；输出会按照调用发生的先后顺序出现。

## 1.5.1 File Copying

Given getchar and putchar, you can write a surprising amount of useful code without knowing anything more about input and output. The simplest example is a program that copies its input to its output one character at a time: 
有了 `getchar` 和 `putchar`，不需要了解更多关于输入输出的知识，就能写出相当多有用的代码。最简单的例子就是一个把输入逐字符复制到输出的程序：

```c
read a character
    while (character is not end-of-file indicator)
    output the character just read
    read a character
```

Converting this into C gives: 
把它转换成C语言，就得到：

```c
#include <stdio.h>

/* copy input to output; 1st version */
main()
{
    int c;

    c = getchar();
    while (c != EOF) {
    putchar(c);
    c = getchar();
    }
}
```

The relational operator != means"not equal to". 
关系运算符 `!=` 表示“不等于”。

What appears to be a character on the keyboard or screen is of course, like everything else, stored internally just as a bit pattern. The type char is specifically meant for storing such character data, but any integer type can be used. We used int for a subtle but important reason. 
在键盘或屏幕上看起来是字符的东西，当然和其他所有内容一样，在内部都是以位模式存储的。`char` 类型专门用于存储这类字符数据，但任何整型都可以使用。我们使用 `int` 有一个微妙但重要的原因。

The problem is distinguishing the end of input from valid data. The solution is that getchar returns a distinctive value when there is no more input, a value that cannot be confused with any real character. This value is called EOF, for"end of file". We must declare c to be a type big enough to hold any value that getchar returns. We can't use char since c must be big enough to hold EOF in addition to any possible char. Therefore we use int. 
问题在于如何区分输入的结束与有效数据。解决办法是：在没有更多输入时，`getchar` 会返回一个特殊的值，该值不会与任何真实字符相混淆，这个值称为 `EOF`（**end of file，文件结束**）。我们必须把 `c` 声明为一种足够大的类型，以便能存放 `getchar` 返回的任何值。不能用 `char`，因为 `c` 除了要能容纳任何可能的字符之外，还必须能容纳 `EOF`。因此我们使用 `int`。

EOF is an integer defined in <stdio.h>, but the specific numeric value doesn't matter as long as it is not the same as any char value. By using the symbolic constant, we are assured that nothing in the program depends on the specific numeric value. 
`EOF` 是在 `<stdio.h>` 中定义的一个整数，其具体数值并不重要，只要它与任何 `char` 类型的值都不相同即可。通过使用这个符号常量，我们可以确保程序中没有任何内容依赖于该具体数值。

> **EOF 不是 ASCII 字符，没有对应的 ASCII 码**。
> ```c
> #define EOF (-1) /* 典型实现，在 <stdio.h> 中定义 */
> ```


The program for copying would be written more concisely by experienced C programmers. In C, any assignment, such as 
有经验的C程序员会把复制程序写得更简洁。在C语言中，任何一个赋值语句，例如：

```c
c = getchar();
```

is an expression and has a value, which is the value of the left hand side after the assignment. This means that a assignment can appear as part of a larger expression. If the assignment of a character to c is put inside the test part of a while loop, the copy program can be written this way: 
都是一个表达式，并且有一个值，即赋值之后左边表达式的值。这意味着赋值可以作为更大表达式的一部分出现。如果把“把字符赋给 `c`”这个赋值放到 `while` 循环的测试部分中，复制程序就可以写成这样：

```c
#include <stdio.h>
/* copy input to output; 2nd version */
main()
{
    int c;

    while ((c = getchar()) != EOF)
    putchar(c);
} 
```

> **任何赋值语句都是表达式**！`c = getchar()` 这个表达式的值，就是赋给 `c` 的那个值。这个值直接和 `EOF` 比较；同时 `c` 也存下了这个值，供循环体内使用。输入control+d就可以了。

The while gets a character, assigns it to c, and then tests whether the character was the endof-file signal. If it was not, the body of the while is executed, printing the character. The while then repeats. When the end of the input is finally reached, the while terminates and so does main. 
`while` 循环读取一个字符，把它赋给 `c`，然后测试这个字符是否为文件结束信号。如果不是，就执行 `while` 的循环体，打印该字符，接着 `while` 循环重复执行。当最终到达输入末尾时，`while` 循环终止，`main` 也随之结束。

This version centralizes the input - there is now only one reference to getchar - and shrinks the program. The resulting program is more compact, and, once the idiom is mastered, easier to read. You'll see this style often. (It's possible to get carried away and create impenetrable code, however, a tendency that we will try to curb.) 
这个版本把输入处理集中到了一处——现在只在一处引用 `getchar`——并缩短了程序。得到的程序更紧凑，而且一旦掌握了这个惯用法，也更容易阅读。你会经常见到这种风格。（不过也可能会走火入魔，写出令人费解的代码，我们会努力避免这种倾向。）

The parentheses around the assignment, within the condition are necessary. The precedence of != is higher than that of =, which means that in the absence of parentheses the relational test != would be done before the assignment =. So the statement 
赋值两侧、条件中的圆括号是必需的。`!=` 的优先级高于 `=`，这意味着如果不加括号，关系测试 `!=` 会先于赋值 `=` 执行。因此，语句

```c
c = getchar() != EOF
```

is equivalent to 
等价于

```c
c = (getchar() != EOF) 
```

This has the undesired effect of setting c to 0 or 1, depending on whether or not the call of getchar returned end of file. (More on this in Chapter 2.) 
这会产生不良后果：`c` 将被设置为 0 或 1，取决于 `getchar` 的调用是否返回了文件结束符。（第2章会进一步讨论这一点。）

Exercsise 1-6. Verify that the expression getchar() != EOF is 0 or 1. 
练习1-6. 验证表达式 `getchar() != EOF` 的值是 0 还是 1。

Exercise 1-7. Write a program to print the value of EOF. 
练习1-7. 编写一个程序，打印 `EOF` 的值。

## 1.5.2 Character Counting

The next program counts characters; it is similar to the copy program. 
下一个程序统计字符数；它与复制程序类似。

```c
#include <stdio.h>

/* count characters in input; 1st version */
main()
{
    long nc;

    nc = 0;
    while (getchar() != EOF)
    ++nc;
    printf("%ld\n", nc);
}
```

The statement 
下面的语句

```c
++nc;
```

presents a new operator, ++, which means increment by one. You could instead write nc = nc + 1 but ++nc is more concise and often more efficient. There is a corresponding operator -- to decrement by 1. The operators ++ and -- can be either prefix operators (++nc) or postfix operators (nc++); these two forms have different values in expressions, as will be shown in Chapter 2, but ++nc and nc++ both increment nc. For the moment we will will stick to the prefix form. 
引入了一个新运算符 `++`，表示加1。你也可以写成 `nc = nc + 1`，但 `++nc` 更简洁，而且通常效率更高。与之对应的运算符 `--` 表示减1。`++` 和 `--` 既可以用作前缀运算符（`++nc`），也可以用作后缀运算符（`nc++`）；如第2章将说明的，这两种形式在表达式中的取值不同，但 `++nc` 和 `nc++` 都会使 `nc` 加1。目前我们只使用前缀形式。

The character counting program accumulates its count in a long variable instead of an int. long integers are at least 32 bits. Although on some machines, int and long are the same size, on others an int is 16 bits, with a maximum value of 32767, and it would take relatively little input to overflow an int counter. The conversion specification %ld tells printf that the corresponding argument is a long integer. 
字符计数程序用 `long` 变量而不是 `int` 来累计计数。`long` 整数至少为32位。虽然在某些机器上 `int` 与 `long` 大小相同，但在另一些机器上 `int` 是16位、最大值为32767，这样一来相对较少的输入就会使 `int` 计数器溢出。转换说明 `%ld` 告诉 `printf` 对应的参数是 `long` 整数。

It may be possible to cope with even bigger numbers by using a double (double precision float). We will also use a for statement instead of a while, to illustrate another way to write the loop. 
使用 `double`（双精度浮点数）可以应对更大的数。我们还将用 `for` 语句代替 `while`，以演示编写循环的另一种方式。

```c
#include <stdio.h>

/* count characters in input; 2nd version */
main()
{
    double nc;

    for (nc = 0; gechar() != EOF; ++nc)
    ;
    printf("%.0f\n", nc);
} 
```

printf uses %f for both float and double; %.0f suppresses the printing of the decimal point and the fraction part, which is zero. 
`printf` 对 `float` 和 `double` 都使用 `%f`；`%.0f` 表示不打印小数点和小数部分（这里小数部分为零）。

The body of this for loop is empty, because all the work is done in the test and increment parts. But the grammatical rules of C require that a for statement have a body. The isolated semicolon, called a null statement, is there to satisfy that requirement. We put it on a separate line to make it visible. 
这个 `for` 循环的循环体是空的，因为所有工作都在测试和增量部分完成了。但C语言的语法规则要求 `for` 语句必须有循环体。这个孤立的单个分号称为空语句，就是为了满足这一要求。我们把它单独放在一行，以便看得清楚。

Before we leave the character counting program, observe that if the input contains no characters, the while or for test fails on the very first call to getchar, and the program produces zero, the right answer. This is important. One of the nice things about while and for is that they test at the top of the loop, before proceeding with the body. If there is nothing to do, nothing is done, even if that means never going through the loop body. Programs should act intelligently when given zero-length input. The while and for statements help ensure that programs do reasonable things with boundary conditions. 
在结束字符计数程序之前，请注意：如果输入不含任何字符，`while` 或 `for` 的测试在第一次调用 `getchar` 时就会失败，程序将输出零，这是正确答案。这一点很重要。`while` 和 `for` 的优点之一是它们在循环顶部、进入循环体之前先进行测试。如果没有事情可做，就什么都不做，哪怕这意味着永远不进入循环体。程序在遇到零长度输入时应当表现合理。`while` 和 `for` 语句有助于确保程序在边界条件下做出合理的行为。

## 1.5.3 Line Counting

The next program counts input lines. As we mentioned above, the standard library ensures that an input text stream appears as a sequence of lines, each terminated by a newline. Hence, counting lines is just counting newlines: 
下一个程序统计输入的行数。如前所述，标准库保证每个输入文本流都表现为一个行序列，每行以换行符结尾。因此，统计行数就是统计换行符的个数：

```c
#include <stdio.h>

/* count lines in input */
main()
{
    int c, nl;

    nl = 0;
    while ((c = getchar()) != EOF)
    if (c == '\n')
    ++nl;
    printf("%d\n", nl);
} 
```

The body of the while now consists of an if, which in turn controls the increment ++nl. The if statement tests the parenthesized condition, and if the condition is true, executes the statement (or group of statements in braces) that follows. We have again indented to show what is controlled by what. 
现在 `while` 的循环体由一条 `if` 语句组成，这条 `if` 又控制着增量语句 `++nl`。`if` 语句测试圆括号中的条件，如果条件为真，就执行其后的语句（或花括号括起来的一组语句）。我们再次使用缩进来表明各部分之间的控制关系。

The double equals sign `==` is the C notation for"is equal to" (like Pascal's single = or Fortran's .EQ.). This symbol is used to distinguish the equality test from the single = that C uses for assignment. A word of caution: newcomers to C occasionally write `=` when they mean `==`. As we will see in Chapter 2, the result is usually a legal expression, so you will get no warning. 
双等号 `==` 是C语言中表示“等于”的记号（类似于Pascal的单个 `=` 或Fortran的 `.EQ.`）。这个符号用于区分相等测试与C语言中用于赋值的单个 `=`。需要提醒的是：C语言新手偶尔会把 `==` 误写成 `=`。正如第2章将要讲到的，这样得到的结果通常仍是一个合法的表达式，因此你不会收到任何警告。

A character written between single quotes represents an integer value equal to the numerical value of the character in the machine's character set. This is called a character constant, although it is just another way to write a small integer. So, for example, 'A' is a character constant; in the ASCII character set its value is 65, the internal representation of the character A. Of course, 'A' is to be preferred over 65: its meaning is obvious, and it is independent of a particular character set. 
写在单引号之间的字符表示一个整数值，它等于该字符在机器字符集中对应的数值。这称为字符常量，虽然它只是书写小整数的另一种方式。例如，`'A'` 是一个字符常量；在ASCII字符集中，它的值是65，即字符A的内部表示。当然，`'A'` 比 65 更可取：它的含义一目了然，而且不依赖于特定的字符集。

The escape sequences used in string constants are also legal in character constants, so '\n' stands for the value of the newline character, which is 10 in ASCII. You should note carefully that '\n' is a single character, and in expressions is just an integer; on the other hand, '\n' is a string constant that happens to contain only one character. The topic of strings versus characters is discussed further in Chapter 2 
字符串常量中使用的转义序列在字符常量中同样合法，例如 `'\n'` 代表换行符的值，在ASCII中为10。请注意区分：`'\n'` 是单个字符，在表达式中只是一个整数；而 `"\n"` 是一个恰好只含一个字符的字符串常量。关于字符串与字符的深入讨论见第2章。

Exercise 1-8. Write a program to count blanks, tabs, and newlines. 
练习1-8. 编写一个程序，统计空格、制表符和换行符的个数。

Exercise 1-9. Write a program to copy its input to its output, replacing each string of one or more blanks by a single blank. 
练习1-9. 编写一个程序，把它的输入复制到输出，并将其中多个连续空格替换为单个空格。

Exercise 1-10. Write a program to copy its input to its output, replacing each tab by \t, each backspace by \b, and each backslash by \\. This makes tabs and backspaces visible in an unambiguous way. 
练习1-10. 编写一个程序，把它的输入复制到输出，将每个制表符替换为 `\t`，每个退格符替换为 `\b`，每个反斜杠替换为 `\\`。这样可以把制表符和退格符以无歧义的方式显示出来。

## 1.5.4 Word Counting

The fourth in our series of useful programs counts lines, words, and characters, with the loose definition that a word is any sequence of characters that does not contain a blank, tab or newline. This is a bare-bones version of the UNIX program wc. 
这是我们一系列实用程序中的第四个，它统计行数、单词数和字符数。这里对“单词”的定义比较宽松：单词是任何不包含空格、制表符或换行符的字符序列。这是UNIX程序 `wc` 的一个最简版本。

```c
#include <stdio.h>

#define IN  1   /* inside a word */
#define OUT 0   /* outside a word */

/* count lines, words, and characters in input */
main()
{
    int c, nl, nw, nc, state;

    state = OUT;
    nl = nw = nc = 0;
    while ((c = getchar()) != EOF) {
        ++nc;
        if (c == '\n')
            ++nl;
        if (c == ' ' || c == '\n' || c == '\t')
            state = OUT;
        else if (state == OUT) {
            state = IN;
            ++nw;
        }
    }
    printf("%d %d %d\n", nl, nw, nc);
}

```

Every time the program encounters the first character of a word, it counts one more word. The variable state records whether the program is currently in a word or not; initially it is"not in a word", which is assigned the value OUT. We prefer the symbolic constants IN and OUT to the literal values 1 and 0 because they make the program more readable. In a program as tiny as this, it makes little difference, but in larger programs, the increase in clarity is well worth the modest extra effort to write it this way from the beginning. You'll also find that it's easier to make extensive changes in programs where magic numbers appear only as symbolic constants. 
程序每遇到一个单词的第一个字符，单词计数就加1。变量 `state` 记录程序当前是否正处在单词之中；初始为“不在单词中”，被赋值为 `OUT`。我们更愿意使用符号常量 `IN` 和 `OUT`，而不是字面值 1 和 0，因为它们使程序更易读。在这么小的程序中，区别不大，但在较大的程序中，从一开始就以这种方式书写所换来的清晰度提升，值得这点额外的工作量。你还会发现，当魔数只以符号常量的形式出现时，对程序进行大规模修改也会容易得多。

The line 
下面这一行

```txt
nl = nw = nc = 0; 
```

sets all three variables to zero. This is not a special case, but a consequence of the fact that an assignment is an expression with the value and assignments associated from right to left. It's as if we had written 
把这三个变量都设置为0。这并非特殊情况，而是“赋值是一个表达式，且赋值从右向左结合”这一事实的必然结果。这就好像我们写的是：

```javascript
nl = (nw = (nc = 0)); 
```

The operator || means OR, so the line 
运算符 `||` 表示“或”（OR），所以这一行

```javascript
if (c == ' ' || c == '\n' || c = '\t') 
```

says"if c is a blank or c is a newline or c is a tab". (Recall that the escape sequence \t is a visible representation of the tab character.) There is a corresponding operator && for AND; its precedence is just higher than ||. Expressions connected by && or || are evaluated left to right, and it is guaranteed that evaluation will stop as soon as the truth or falsehood is known. If c is a blank, there is no need to test whether it is a newline or tab, so these tests are not made. This isn't particularly important here, but is significant in more complicated situations, as we will soon see. 
表示“如果 `c` 是空格，或 `c` 是换行符，或 `c` 是制表符”。（回想一下，转义序列 `\t` 是制表符的可见表示。）与之对应还有表示“与”（AND）的运算符 `&&`，其优先级比 `||` 略高。由 `&&` 或 `||` 连接的表达式从左到右求值，并且保证一旦真假已定，求值就会立即停止。如果 `c` 是空格，就无需再测试它是否为换行符或制表符，因此这两项测试不会执行。在这里这并不太重要，但在更复杂的情况下就很有意义了，我们很快会看到。

The example also shows an else, which specifies an alternative action if the condition part of an if statement is false. The general form is 
这个例子还展示了 `else`，它指定当 `if` 语句的条件部分为假时要执行的替代动作。其一般形式为：

```c
if (expression)
    statement1
else
    statement2
```

One and only one of the two statements associated with an if-else is performed. If the expression is true, statement<sub>1</sub> is executed; if not, statement<sub>2</sub> is executed. Each statement can be a single statement or several in braces. In the word count program, the one after the else is an if that controls two statements in braces. 
与一个 `if-else` 相关联的两条语句中有且仅有一条会被执行：表达式为真时执行 `statement1`，否则执行 `statement2`。每条语句既可以是单条语句，也可以是花括号括起来的一组语句。在单词计数程序中，`else` 后面是一条 `if`，它控制着花括号中的两条语句。

> 为啥他不直接统计空格+回车的数量，还要弄inside和outside：**多个连续空白对应一个词**，直接数空白会数错。

Exercise 1-11. How would you test the word count program? What kinds of input are most likely to uncover bugs if there are any? 
练习1-11. 你会怎样测试这个单词计数程序？如果有错误，什么样的输入最有可能发现这些错误？

Exercise 1-12. Write a program that prints its input one word per line. 
练习1-12. 编写一个程序，以每行一个单词的形式打印它的输入。

## 1.6 Arrays

Let is write a program to count the number of occurrences of each digit, of white space characters (blank, tab, newline), and of all other characters. This is artificial, but it permits us to illustrate several aspects of C in one program. 
让我们写一个程序，统计每个数字出现的次数、空白字符（空格、制表符、换行符）出现的次数，以及其他所有字符出现的次数。这个需求是人为设计的，但它让我们能在一个程序中演示C语言的多个方面。

There are twelve categories of input, so it is convenient to use an array to hold the number of occurrences of each digit, rather than ten individual variables. Here is one version of the program: 
输入共有12类，因此用一个数组来存放每个数字出现的次数，比用10个独立的变量更方便。下面是程序的一个版本：

```c
#include <stdio.h>

/* count digits, white space, others */
main()
{
    int c, i, nwhite, nother;
    int ndigit[10];

    nwhite = nother = 0;
    for (i = 0; i < 10; ++i)
    ndigit[i] = 0;

    while ((c = getchar()) != EOF)
    if (c >= '0' && c <= '9')
    ++ndigit[c-'0'];
    else if (c == '' || c == '\n' || c == '\t')
    ++nwhite;
    else
    ++another;

    printf("digits =");
    for (i = 0; i < 10; ++i)
    printf("%d", ndigit[i]);
    printf(%, white space = %d, other = %d\n",
    nwhite, nother);
} 
```

```txt
digits = 9 3 0 0 0 0 0 0 0 1, white space = 123, other = 345
```

The declaration 
下面的声明

```c
int ndigit[10]; 
```

declares ndigit to be an array of 10 integers. Array subscripts always start at zero in C, so the elements are ndigit[0], ndigit[1], ..., ndigit[9]. This is reflected in the for loops that initialize and print the array. 
声明 `ndigit` 是一个包含10个整数的数组。在C语言中，数组下标总是从0开始，因此元素为 `ndigit[0]`、`ndigit[1]`、……、`ndigit[9]`。这一点体现在初始化和打印该数组的 `for` 循环中。

A subscript can be any integer expression, which includes integer variables like i, and integer constants. 
下标可以是任何整型表达式，其中包括像 `i` 这样的整型变量和整型常量。

This particular program relies on the properties of the character representation of the digits. For example, the test 
这个程序利用了数字字符表示形式的特性。例如，测试

```c
if (c >= '0' && c <= '9') 
```

determines whether the character in c is a digit. If it is, the numeric value of that digit is 
判断 `c` 中的字符是否为数字。如果是，该数字的数值就是

```c
c - '0' 
```

This works only if '0', '1', ..., '9' have consecutive increasing values. Fortunately, this is true for all character sets. 
只有当 `'0'`、`'1'`、……、`'9'` 的值连续递增时，这种做法才有效。幸运的是，所有字符集都满足这一点。

By definition, chars are just small integers, so char variables and constants are identical to ints in arithmetic expressions. This is natural and convenient; for example c-'0' is an integer expression with a value between 0 and 9 corresponding to the character '0' to '9' stored in c, and thus a valid subscript for the array ndigit. 
根据定义，`char` 只是小整数，因此 `char` 变量与常量在算术表达式中与 `int` 完全等价。这既自然又方便；例如，`c-'0'` 是一个整型表达式，其值介于0到9之间，对应于存储在 `c` 中的字符 `'0'` 到 `'9'`，因此可以作为数组 `ndigit` 的有效下标。

The decision as to whether a character is a digit, white space, or something else is made with the sequence 
判断一个字符是数字、空白字符还是其他字符，是由下面这段代码完成的：

```c
if (c >= '0' && c <= '9')
    ++ndigit[c-'0'];
else if (c == '' || c == '\n' || c == '\t')
    ++nwhite;
else
    ++another; 
```

The pattern 
下面这种模式

```c
if (condition1)
    statement1
else if (condition2)
    statement2
    ...
else
    statementn
```

occurs frequently in programs as a way to express a multi-way decision. The conditions are evaluated in order from the top until some condition is satisfied; at that point the corresponding statement part is executed, and the entire construction is finished. (Any statement can be several statements enclosed in braces.) If none of the conditions is satisfied, the statement after the final else is executed if it is present. If the final else and statement are omitted, as in the word count program, no action takes place. There can be any number of 
在程序中经常出现，用来表达多路判定。各条件自上而下依次求值，直到某个条件满足为止；此时执行相应的语句部分，整个构造即告结束。（任何语句都可以是花括号括起来的若干条语句。）如果所有条件都不满足，则执行最后一个 `else` 后面的语句（如果有）。如果像单词计数程序那样省略了最后的 `else` 和语句，则不执行任何动作。在最初的 `if` 与最终的 `else` 之间，可以有任意多个

```txt
else if(condition)
statement 
```

groups between the initial if and the final else. 
这样的组合。

As a matter of style, it is advisable to format this construction as we have shown; if each if were indented past the previous else, a long sequence of decisions would march off the right side of the page. 
就风格而言，建议像我们上面展示的那样排版这一构造；如果每个 `if` 都比前一个 `else` 缩进得更靠右，一长串判定就会不断向页面右侧延伸出去。

The switch statement, to be discussed in Chapter 4, provides another way to write a multiway branch that is particulary suitable when the condition is whether some integer or character expression matches one of a set of constants. For contrast, we will present a switch version of this program in Section 3.4. 
第4章将要讨论的 `switch` 语句提供了另一种编写多路分支的方法，当条件是判断某个整型或字符表达式是否与一组常量中的某一个相匹配时，它特别适用。作为对比，我们将在3.4节给出这个程序的 `switch` 版本。

Exercise 1-13. Write a program to print a histogram of the lengths of words in its input. It is easy to draw the histogram with the bars horizontal; a vertical orientation is more challenging. 
练习1-13. 编写一个程序，打印其输入中单词长度的直方图。用水平方向的条形很容易绘制直方图；采用垂直方向则更具挑战性。

Exercise 1-14. Write a program to print a histogram of the frequencies of different characters in its input. 
练习1-14. 编写一个程序，打印其输入中各个字符出现频率的直方图。

## 1.7 Functions

In C, a function is equivalent to a subroutine or function in Fortran, or a procedure or function in Pascal. A function provides a convenient way to encapsulate some computation, which can then be used without worrying about its implementation. With properly designed functions, it is possible to ignore how a job is done; knowing what is done is sufficient. C makes the sue of functions easy, convinient and efficient; you will often see a short function defined and called only once, just because it clarifies some piece of code. 
在C语言中，函数相当于Fortran中的子程序或函数、Pascal中的过程或函数。函数为把计算封装起来提供了一种便利的方式，之后使用它时无需关心其实现。对于设计得当的函数，可以忽略“怎样做”，只需知道“做什么”就够了。C语言让函数的使用简单、方便且高效；你会经常看到定义后只被调用一次的短函数，仅仅因为它能使某段代码更清晰。

So far we have used only functions like printf, getchar and putchar that have been provided for us; now it's time to write a few of our own. Since C has no exponentiation operator like the ** of Fortran, let us illustrate the mechanics of function definition by writing a function power(m,n) to raise an integer m to a positive integer power n. That is, the value of power(2,5) is 32. This function is not a practical exponentiation routine, since it handles only positive powers of small integers, but it's good enough for illustration.(The standard library contains a function pow(x,y) that computes x .) 
到目前为止，我们用到的只是像 `printf`、`getchar` 和 `putchar` 这样由标准库提供的函数；现在是时候自己写几个了。由于C语言没有像Fortran的 `**` 那样的求幂运算符，我们通过编写函数 `power(m,n)` 来演示函数定义的机制，其功能是计算整数 `m` 的 `n`（正整数）次幂。也就是说，`power(2,5)` 的值是32。这个函数并不是实用的求幂例程，因为它只能处理小整数的正整数次幂，但用来演示已经足够。（标准库中有一个计算 x^y 的函数 `pow(x,y)`。）

Here is the function power and a main program to exercise it, so you can see the whole structure at once. 
下面是 `power` 函数以及一个调用它的 `main` 程序，这样你可以一次看到完整的结构。

```c
#include <stdio.h>

int power(int m, int n);

/* test power function */
main()
{
    int i;

    for (i = 0; i < 10; ++i)
    printf("%d %d %d\n", i, power(2,i), power(-3,i));
    return 0;
}

/* power: raise base to n-th power; n >= 0 */
int power(int base, int n)
{
    int i, p;

    p = 1;
    for (i = 1; i <= n; ++i)
      p = p * base;
    return p;
}
```

A function definition has this form: 
函数定义的一般形式为：

```lua
return-type function-name(parameter declarations, if any)
{
    declarations
    statements
} 
```

Function definitions can appear in any order, and in one source file or several, although no function can be split between files. If the source program appears in several files, you may have to say more to compile and load it than if it all appears in one, but that is an operating system matter, not a language attribute. For the moment, we will assume that both functions are in the same file, so whatever you have learned about running C programs will still work. 
函数定义可以按任意顺序出现在一个或多个源文件中，虽然不能把一个函数拆分到多个文件里。如果源程序分布在多个文件中，编译和加载它时要做的事就比全部放在一个文件中要多一些，但这是操作系统层面的事，与语言本身无关。目前我们假定两个函数都在同一个文件中，因此你已学到的关于运行C程序的知识依然适用。

The function power is called twice by main, in the line 
`main` 在下面这一行中两次调用了 `power`：

```c
printf("%d %d %d\n", i, power(2,i), power(-3,i));
```

Each call passes two arguments to power, which each time returns an integer to be formatted and printed. In an expression, power(2,i) is an integer just as 2 and i are. (Not all functions produce an integer value; we will take this up in Chapter 4.) 
每次调用都向 `power` 传递两个参数，每次 `power` 都返回一个整数，该整数随后被格式化并打印。在表达式中，`power(2,i)` 就像2和 `i` 一样是一个整数。（并非所有函数都返回整数值；第4章会讨论这一点。）

The first line of power itself, 
`power` 函数自己的第一行：

```c
int power(int base, int n) 
```

declares the parameter types and names, and the type of the result that the function returns. The names used by power for its parameters are local to power, and are not visible to any other function: other routines can use the same names without conflict. This is also true of the variables i and p: the i in power is unrelated to the i in main. 
声明了参数的类型与名字，以及函数返回结果的类型。`power` 给参数起的名字是 `power` 的局部变量，对其他函数不可见：其他例程可以使用相同的名字而不会冲突。变量 `i` 和 `p` 也是如此：`power` 中的 `i` 与 `main` 中的 `i` 毫不相干。

We will generally use parameter for a variable named in the parenthesized list in a function. The terms formal argument and actual argument are sometimes used for the same distinction. 
我们一般把函数括号列表中命名的变量称为**参数（parameter）**。有时也用**形式参数（formal argument）** 与**实际参数（actual argument）** 这两个术语来表示同样的区别。

> K&R 搬出 formal argument / actual argument 这种术语，是因为**写教材的人需要精确命名来讨论边界情况**，但对初学者来说它就是把“自己起名字”包装得玄乎了。那这套区分到底啥时候才“有用”？当两边用的是同一个名字时，如果没有“形参/实参”这个概念，你就只能每次啰嗦地解释“括号里那个 n 和外面那个 n 不是同一个 n”。有了术语，一句话：“形参 n 屏蔽了外面的 n”。

The value that power computes is returned to main by the return: statement. Any expression may follow return: 
`power` 计算出的值通过 `return` 语句返回给 `main`。`return` 后面可以跟任何表达式：

```c
return expression;
```

A function need not return a value; a return statement with no expression causes control, but no useful value, to be returned to the caller, as does"falling off the end" of a function by reaching the terminating right brace. And the calling function can ignore a value returned by a function. 
函数不一定都有返回值；不带表达式的 `return` 语句会把控制权（但不返回有用的值）交还调用者，函数执行到结尾的右花括号而“掉出函数”时也是如此。调用函数也可以忽略函数返回的值。

You may have noticed that there is a return statement at the end of main. Since main is a function like any other, it may return a value to its caller, which is in effect the environment in which the program was executed. Typically, a return value of zero implies normal termination; non-zero values signal unusual or erroneous termination conditions. In the interests of simplicity, we have omitted return statements from our main functions up to this point, but we will include them hereafter, as a reminder that programs should return status to their environment. 
你可能已经注意到 `main` 的结尾有一条 `return` 语句。由于 `main` 与其他函数一样也是函数，它可以向调用者返回一个值，而这个调用者实际上就是程序执行所处的环境。通常约定：返回值为零表示正常结束；非零值表示异常或错误的终止条件。为简单起见，前面我们省略了各 `main` 函数中的 `return` 语句，但从现在开始会加上它，以提醒大家：程序应当向其环境返回状态。

The declaration 
下面的声明

```c
int power(int base, int n); 
```

just before main says that power is a function that expects two int arguments and returns an int. This declaration, which is called a function prototype, has to agree with the definition and uses of power. It is an error if the definition of a function or any uses of it do not agree with its prototype. 
它出现在 `main` 之前，说明 `power` 是一个函数，它期望两个 `int` 参数并返回一个 `int`。这个声明称为**函数原型（function prototype）**，必须与 `power` 的定义和用法一致。如果函数的定义或任何用法与原型不一致，就是错误。

parameter names need not agree. Indeed, parameter names are optional in a function prototype, so for the prototype we could have written 
但参数名不必与定义一致。实际上，函数原型中的参数名是可选的，因此原型也可以写成：

```c
int power(int, int); 
```

Well-chosen names are good documentation however, so we will often use them. 
不过，选用恰当的名字是很好的文档说明，所以我们经常使用参数名。

A note of history: the biggest change between ANSI C and earlier versions is how functions are declared and defined. In the original definition of C, the power function would have been written like this: 
一点历史：ANSI C 与更早版本之间最大的变化就是函数的声明与定义方式。按照C语言最初的形式，`power` 函数本来会写成这样：

```c
/* power: raise base to n-th power; n >= 0 */
/* (old-style version) */
power(base, n)
int base, n;
{
    int i, p;
    p = 1;
    for (i = 1; i <= n; ++i)
    p = p * base;
    return p;
} 
```

The parameters are named between the parentheses, and their types are declared before opening the left brace; undeclared parameters are taken as int. (The body of the function is the same as before.) 
参数名放在圆括号之间，参数类型在开左花括号之前声明；未声明的参数默认为 `int`。（函数体与之前相同。）

The declaration of power at the beginning of the program would have looked like this: 
程序开头对 `power` 的声明本来会是这样：

```c
int power(); 
```

No parameter list was permitted, so the compiler could not readily check that power was being called correctly. Indeed, since by default power would have been assumed to return an int, the entire declaration might well have been omitted. 
原型中不允许出现参数列表，因此编译器难以检查 `power` 是否被正确调用。而且，由于默认假定 `power` 返回 `int`，整个声明很可能干脆被省略掉。

The new syntax of function prototypes makes it much easier for a compiler to detect errors in the number of arguments or their types. The old style of declaration and definition still works in ANSI C, at least for a transition period, but we strongly recommend that you use the new form when you have a compiler that supports it. 
函数原型的新语法使编译器更容易检测出参数个数或类型方面的错误。旧的声明与定义风格在ANSI C中仍然有效（至少在过渡期内如此），但如果你使用的编译器支持新形式，我们强烈建议你使用新形式。

> **Java/Python 不是没有声明，而是编译器/解释器替你把这一步干了**。C 要你自己写，根本原因是它的历史包袱和工作方式。核心原因：C 编译器是“单遍扫描”的！1970 年代 K&R 写 C 时，机器内存以 KB 计，编译器设计成**只从上往下读一遍文件**（single pass），读完就出目标码，绝不回头。这就带来一个死规矩：**编译器编译到某一行时，只认识它已经“见过”的东西**。不过，C23 标准（2024 年）正式废除了“无原型函数声明”，加上 clang/gcc 的现代化改造，**你只要把函数定义写在调用之前，就完全不用手写原型**。你现在手写原型，本质上是在体验 1989 年 ANSI C 的世界观。

Exercise 1.15. Rewrite the temperature conversion program of Section 1.2 to use a function for conversion. 
练习1.15. 重写1.2节中的温度转换程序，把转换部分改用函数实现。

## 1.8 Arguments - Call by Value

One aspect of C functions may be unfamiliar to programmers who are used to some other languages, particulary Fortran. In C, all function arguments are passed"by value." This means that the called function is given the values of its arguments in temporary variables rather than the originals. This leads to some different properties than are seen with"call by reference" languages like Fortran or with var parameters in Pascal, in which the called routine has access to the original argument, not a local copy. 
对于习惯了其他某些语言（尤其是Fortran）的程序员来说，C函数的一个方面可能显得陌生：在C语言中，所有函数参数都是 **“按值传递”** 的。这就是说，**被调用函数得到的是参数值在临时变量中的副本，而不是原始变量本身**。这与Fortran等“按引用调用”语言或Pascal中的 `var` 参数所表现出的性质不同，后者中被调用的例程访问的是原始参数，而不是本地副本。

> 那C 的结构体如何表现？复制整个东西！这是很多人意料之外的——**C 的结构体按值传递时，是真的把整个结构体逐字节复制一份**。C 的指针是"按值传递”的补丁，如果需要引用传递，但是C只能按值传递，错译引出了传地址的值来进行等价。大部分人学指针痛苦，就是因为教材直接从 `int *p` 开始，跳过了这层对"按值传递”的思考。

Call by value is an asset, however, not a liability. It usually leads to more compact programs with fewer extraneous variables, because parameters can be treated as conveniently initialized local variables in the called routine. For example, here is a version of power that makes use of this property. 
不过，按值调用是优点而非缺点。它通常使程序更紧凑、少了多余的变量，因为参数可以被当作被调用例程中已方便初始化好的局部变量来对待。例如，下面这个版本的 `power` 就利用了这一特性。

```c
/* power: raise base to n-th power; n >= 0; version 2 */
int power(int base, int n)
{
    int p;

    for (p = 1; n > 0; --n)
    p = p * base;
    return p;
} 
```

The parameter n is used as a temporary variable, and is counted down (a for loop that runs backwards) until it becomes zero; there is no longer a need for the variable i. Whatever is done to n inside power has no effect on the argument that power was originally called with. 
参数 `n` 被用作临时变量，它递减计数（一个反向运行的 `for` 循环）直到变为0，这样就不再需要变量 `i` 了。在 `power` 内部对 `n` 做的任何事，都不会影响 `power` 调用时最初传入的那个参数。

When necessary, it is possible to arrange for a function to modify a variable in a calling routine. The caller must provide the address of the variable to be set (technically a pointer to the variable), and the called function must declare the parameter to be a pointer and access the variable indirectly through it. We will cover pointers in Chapter 5. 
必要时，也可以让函数修改调用例程中的变量。调用者必须提供要设置的变量的地址（技术上是指向该变量的指针），而被调用函数必须把参数声明为指针，并通过它间接访问该变量。第5章将讨论指针。

The story is different for arrays. When the name of an array is used as an argument, the value passed to the function is the location or address of the beginning of the array - there is no copying of array elements. By subscripting this value, the function can access and alter any argument of the array. This is the topic of the next section. 
数组的情况则不同。当数组名用作参数时，传递给函数的值是数组起始处的位置或地址——不会复制数组元素。通过对这个值做下标运算，函数可以访问并修改数组的任何元素。这是下一节的主题。

## 1.9 Character Arrays

The most common type of array in C is the array of characters. To illustrate the use of character arrays and functions to manipulate them, let's write a program that reads a set of text lines and prints the longest. The outline is simple enough: 
C语言中最常见的数组类型是字符数组。为了说明字符数组及操作它们的函数的用法，我们来写一个程序：读入一组文本行，并打印其中最长的一行。其轮廓非常简单：

```c
while (there's another line)
    if (it's longer than the previous longest)
    (save it)
    (save its length)
print longest line 
```

This outline makes it clear that the program divides naturally into pieces. One piece gets a new line, another saves it, and the rest controls the process. 
这个轮廓清楚地表明，程序可以自然地划分为若干部分：一部分获取新的一行，另一部分保存它，其余部分控制整个过程。

Since things divide so nicely, it would be well to write them that way too. Accordingly, let us first write a separate function getline to fetch the next line of input. We will try to make the function useful in other contexts. At the minimum, getline has to return a signal about possible end of file; a more useful design would be to return the length of the line, or zero if end of file is encountered. Zero is an acceptable end-of-file return because it is never a valid line length. Every text line has at least one character; even a line containing only a newline has length 1. 
既然划分得这么自然，代码也最好按这个方式来写。因此，我们首先编写一个单独的函数 `getline` 来获取输入的下一行。我们尽量让这个函数在其他场合也有用。至少，`getline` 必须返回一个关于可能遇到文件结束的信号；更有用的设计是返回行的长度，遇到文件结束则返回0。0是可以接受的文件结束返回值，因为它不可能是有效的行长。每行文本至少有一个字符；即使一行只包含换行符，其长度也是1。

When we find a line that is longer than the previous longest line, it must be saved somewhere. This suggests a second function, copy, to copy the new line to a safe place. 
当找到比之前最长行更长的一行时，必须把它保存在某处。这提示我们需要第二个函数 `copy`，把新行复制到一个安全的位置。

Finally, we need a main program to control getline and copy. Here is the result. 
最后，我们需要一个主程序来控制 `getline` 和 `copy`。结果如下。

```c
#include <stdio.h>
#define MAXLINE 1000    /* maximum input line length */

int getline(char line[], int maxline);
void copy(char to[], char from[]);

/* print the longest input line */
main()
{
    int len;               /* current line length */
    int max;               /* maximum length seen so far */
    char line[MAXLINE];    /* current input line */
    char longest[MAXLINE]; /* longest line saved here */

    max = 0;
    while ((len = getline(line, MAXLINE)) > 0)
        if (len > max) {
            max = len;
            copy(longest, line);
        }
    if (max > 0)    /* there was a line */
        printf("%s", longest);
    return 0;
}

/* getline: read a line into s, return length */
int getline(char s[], int lim)
{
    int c, i;

    for (i = 0; i < lim - 1 && (c = getchar()) != EOF && c != '\n'; ++i)
        s[i] = c;
    if (c == '\n') {
        s[i] = c;
        ++i;
    }
    s[i] = '\0';
    return i;
}

/* copy: copy 'from' into 'to'; assume to is big enough */
void copy(char to[], char from[])
{
    int i;

    i = 0;
    while ((to[i] = from[i]) != '\0')
        ++i;
}

```

The functions getline and copy are declared at the beginning of the program, which we assume is contained in one file. 
函数 `getline` 和 `copy` 在程序开头做了声明，我们假定程序全部放在同一个文件里。

main and getline communicate through a pair of arguments and a returned value. In getline, the arguments are declared by the line 
`main` 与 `getline` 通过一对参数和一个返回值进行通信。在 `getline` 中，参数由这一行声明：

```c
int getline(char s[], int lim)
```

which specifies that the first argument, s, is an array, and the second, lim, is an integer. The purpose of supplying the size of an array in a declaration is to set aside storage. The length of an array s is not necessary in getline since its size is set in main. getline uses return to send a value back to the caller, just as the function power did. This line also declares that getline returns an int; since int is the default return type, it could be omitted. 
它说明第一个参数 `s` 是一个数组，第二个参数 `lim` 是整数。声明中提供数组大小的目的是为其分配存储空间。`getline` 中并不需要数组 `s` 的长度，因为它的大小已在 `main` 中设定。`getline` 用 `return` 向调用者回送一个值，与函数 `power` 一样。这一行还声明了 `getline` 返回一个 `int`；由于 `int` 是默认的返回类型，本可以省略。

Some functions return a useful value; others, like copy, are used only for their effect and return no value. The return type of copy is void, which states explicitly that no value is returned. 
有些函数返回有用的值；另一些函数（如 `copy`）只凭其效果使用，不返回值。`copy` 的返回类型是 `void`，它显式声明不返回任何值。

getline puts the character '\0' (the null character, whose value is zero) at the end of the array it is creating, to mark the end of the string of characters. This conversion is also used by the C language: when a string constant like 
`getline` 把字符 `'\0'`（空字符，其值为0）放到它所构造的数组末尾，以标记字符序列的结束。这一约定也被C语言本身使用：当

```c
"hello\n"
```

appears in a C program, it is stored as an array of characters containing the characters in the string and terminated with a '\0' to mark the end. 
这样的字符串常量出现在C程序中时，它被存储为一个字符数组，其中包含字符串里的各字符，并以一个 `'\0'` 结尾来标记结束。

<table><tr><td>h</td><td>e</td><td>l</td><td>l</td><td>o</td><td>\n</td><td>\0</td></tr></table>

The %s format specification in printf expects the corresponding argument to be a string represented in this form. copy also relies on the fact that its input argument is terminated with a '\0', and copies this character into the output. 
`printf` 中的 `%s` 格式说明要求对应的参数是以这种形式表示的字符串。`copy` 同样依赖其输入参数以 `'\0'` 结尾这一事实，并把该字符复制到输出中。

It is worth mentioning in passing that even a program as small as this one presents some sticky design problems. For example, what should main do if it encounters a line which is bigger than its limit? getline works safely, in that it stops collecting when the array is full, even if no newline has been seen. By testing the length and the last character returned, main can determine whether the line was too long, and then cope as it wishes. In the interests of brevity, we have ignored this issue. 
顺便提一句，即使像这样一个很小的程序，也提出了一些棘手的设计问题。例如，如果 `main` 遇到超过其限度的行该怎么办？`getline` 的处理是安全的：即使没有看到换行符，它也会在数组填满时停止收集。通过测试返回的长度和最后一个字符，`main` 可以确定该行是否太长，然后按自己的意愿处理。为简短起见，我们忽略了这个问题。

There is no way for a user of getline to know in advance how long an input line might be, so getline checks for overflow. On the other hand, the user of copy already knows (or can find out) how big the strings are, so we have chosen not to add error checking to it. 
`getline` 的使用者无法预先知道输入行可能有多长，因此 `getline` 会检查溢出。另一方面，`copy` 的使用者已经知道（或者能够查明）字符串的大小，所以我们没有为它增加错误检查。

> redis的SDS结构就是对`\0`的叛逃，它用了一个结构体来表示字符串，len来代表长度，如果len范围内有`\0`，那么这个`\0`会认为是普通的字符串，而不是像传统的C语言函数认为字符串就结束了。
>```c
>struct sdshdr {
 >   int len;      /* 已使用的长度 —— 自己记账 */
 >   int free;     /* 未使用的空间 */
>    char buf[];   /* 真正的数据，末尾仍然放一个 '\0' */
>};
>```

Exercise 1-16. Revise the main routine of the longest-line program so it will correctly print the length of arbitrary long input lines, and as much as possible of the text. 
练习1-16. 修改最长行程序的主例程，使其能正确打印任意长的输入行的长度，并尽可能多地打印该行的文本。

Exercise 1-17. Write a program to print all input lines that are longer than 80 characters. 
练习1-17. 编写一个程序，打印所有长度超过80个字符的输入行。

Exercise 1-18. Write a program to remove trailing blanks and tabs from each line of input, and to delete entirely blank lines. 
练习1-18. 编写一个程序，删除每行输入末尾的空格和制表符，并完全删除空行。

Exercise 1-19. Write a function reverse(s) that reverses the character string s. Use it to write a program that reverses its input a line at a time. 
练习1-19. 编写函数 `reverse(s)`，把字符串 `s` 倒置。用它编写一个程序，逐行倒置其输入。

## 1.10 External Variables and Scope

The variables in main, such as line, longest, etc., are private or local to main. Because they are declared within main, no other function can have direct access to them. The same is true of the variables in other functions; for example, the variable i in getline is unrelated to the i in copy. Each local variable in a function comes into existence only when the function is called, and disappears when the function is exited. This is why such variables are usually known as automatic variables, following terminology in other languages. We will use the term automatic henceforth to refer to these local variables. (Chapter 4 discusses the static storage class, in which local variables do retain their values between calls.) 
`main` 中的变量（如 `line`、`longest` 等）是 `main` 私有的，即局部的。因为它们是在 `main` 内声明的，其他函数无法直接访问它们。其他函数中的变量也是如此；例如，`getline` 中的变量 `i` 与 `copy` 中的 `i` 互不相干。**函数中的每个局部变量只在函数被调用时产生，在函数退出时消失。因此这类变量通常被称为自动变量**，这沿用了其他语言的术语。今后我们将用“自动变量”来指代这些局部变量。（第4章讨论 `static` 存储类，其中的局部变量在多次调用之间保留其值。）

Because automatic variables come and go with function invocation, they do not retain their values from one call to the next, and must be explicitly set upon each entry. If they are not set, they will contain garbage. 
由于自动变量随函数调用而来去，它们在两次调用之间不保留值，**必须在每次进入函数时显式设置**。如果不设置，其中将是垃圾值。

As an alternative to automatic variables, it is possible to define variables that are external to all functions, that is, variables that can be accessed by name by any function. (This mechanism is rather like Fortran COMMON or Pascal variables declared in the outermost block.) Because external variables are globally accessible, they can be used instead of argument lists to communicate data between functions. Furthermore, because external variables remain in existence permanently, rather than appearing and disappearing as functions are called and exited, they retain their values even after the functions that set them have returned. 
作为自动变量的替代，可以定义**对一切函数都是外部的变量，即任何函数都可以按名字访问的变量**。（这一机制很像Fortran的COMMON或Pascal在最外层块中声明的变量。）由于外部变量是全局可访问的，它们可以代替参数列表在函数之间传递数据。此外，**外部变量是永久存在的**，不会随函数的调用与退出而出现又消失，即使设置它们的函数已经返回，它们的值依然保持。

An external variable must be defined, exactly once, outside of any function; this sets aside storage for it. The variable must also be declared in each function that wants to access it; this states the type of the variable. The declaration may be an explicit extern statement or may be implicit from context. To make the discussion concrete, let us rewrite the longest-line program with line, longest, and max as external variables. This requires changing the calls, declarations, and bodies of all three functions. 
外部变量必须在所有函数之外定义一次且仅一次，这会为它分配存储空间。想要访问它的每个函数中还必须声明该变量，以说明其类型。声明可以是显式的 `extern` 语句，也可以由上下文隐含。为了把讨论落到实处，我们把最长行程序改写为以 `line`、`longest` 和 `max` 作为外部变量的版本。这需要修改所有三个函数的调用、声明和函数体。

> * 栈（stack）： 自动变量。函数调用时压入，退出时弹出 → "随调用生死" 
> * **静态区（data segment）**：**外部变量**。程序启动时就在，程序结束才消失 → "永久存在" 的真正住址 → 编译期就定好了位置和大小，连地址都是编译时算好的 
> * **堆（heap）**： **malloc/free 的地盘**。手动申请、手动释放 → 生命周期完全由你控制，和上面两种都不同
> * C: 三块地全暴露，你亲手管理（malloc/free、栈大小、全局生命周期）
> * Rust: 三块地都在，但编译器替你管边界（Box→堆，Drop→自动释放，static→类型系统约束）
> * Java: 堆吞掉大半，GC 全管，static 被 JVM 特殊对待
> * Python: 堆吞掉一切对象，栈上只剩"名字"，GC 全管

```c
#include <stdio.h>

#define MAXLINE 1000    /* maximum input line size */

int max;    /* maximum length seen so far */
char line[MAXLINE];    /* current input line */
char longest[MAXLINE];    /* longest line saved here */

int getline(void);
void copy(void);

/* print longest input line; specialized version */
main()
{
    int len;
    extern int max;
    extern char longest[];
    max = 0;
    while ((len = getline()) > 0)
    if (len > max) {
    max = len;
    copy();
    }
    if (max > 0)    /* there was a line */
    printf("%s", longest);
    return 0;
} 

/* getline: specialized version */
int getline(void)
{
    int c, i;
    extern char line[];
    for (i = 0; i < MAXLINE - 1
    && (c=getchar)) != EOF && c != '\n'; ++i)
    line[i] = c;
    if (c == '\n') {
    line[i] = c;
    ++i;
    }
    line[i] = '\0';
    return i;
}

/* copy: specialized version */
void copy(void)
{
    int i;
    extern char line[], longest[];
    i = 0;
    while ((longest[i] = line[i]) != '\0')
    ++i;
} 
```

The external variables in main, getline and copy are defined by the first lines of the example above, which state their type and cause storage to be allocated for them. Syntactically, external definitions are just like definitions of local variables, but since they occur outside of functions, the variables are external. Before a function can use an external variable, the name of the variable must be made known to the function; the declaration is the same as before except for the added keyword extern. 
上面示例开头的那几行定义了 `main`、`getline` 和 `copy` 中的外部变量，说明了它们的类型并为其分配存储空间。从语法上说，外部定义与局部变量的定义一样，只是由于它们出现在函数之外，变量才是外部的。函数在使用外部变量之前，必须让该变量的名字对这个函数是已知的；声明与之前相同，只是增加了一个关键字 `extern`。

> ```c
> /* 在某个 .c 文件里 —— 定义（definition）：真正圈地 */
> char line[MAXLINE];      /* 编译器在这里分配 1000 字节，只此一份 */
> 
> /* 在别的函数/文件里 —— 声明（declaration）：报个名字，指向外面那块地 */
> extern char line[];      /* "别给我分内存！line 在别处已有了，我只借用名字" */
> ```

In certain circumstances, the extern declaration can be omitted. If the definition of the external variable occurs in the source file before its use in a particular function, then there is no need for an extern declaration in the function. The extern declarations in main, getline and copy are thus redundant. In fact, common practice is to place definitions of all external variables at the beginning of the source file, and then omit all extern declarations. 
在某些情况下，`extern` 声明可以省略。如果外部变量的定义出现在源文件中该变量被某个函数使用之前，那么该函数中就不需要 `extern` 声明。因此 `main`、`getline` 和 `copy` 中的 `extern` 声明是多余的。实际上，常见的做法是把所有外部变量的定义放在源文件的开头，然后省略所有 `extern` 声明。

If the program is in several source files, and a variable is defined in file1 and used in file2 and file3, then extern declarations are needed in file2 and file3 to connect the occurrences of the variable. The usual practice is to collect extern declarations of variables and functions in a separate file, historically called a header, that is included by #include at the front of each source file. The suffix .h is conventional for header names. The functions of the standard library, for example, are declared in headers like <stdio.h>. This topic is discussed at length in Chapter 4, and the library itself in Chapter 7 and Appendix B. 
如果程序分布在**多个源文件**中，而**某个变量在 file1 中定义、在 file2 和 file3 中使用，那么 file2 和 file3 中就需要 `extern` 声明**，把该变量的各处出现连接起来。通常的做法是把变量和函数的 `extern` 声明集中到一个单独的文件中，历史上称为**头文件（header）**，在每个源文件的开头用 `#include` 包含进来。头文件名的后缀约定为 `.h`。例如，标准库的函数就声明在 `<stdio.h>` 这类头文件中。这一话题将在第4章详细讨论，标准库本身在第7章和附录B中讨论。

Since the specialized versions of getline and copy have no arguments, logic would suggest that their prototypes at the beginning of the file should be getline() and copy(). But for compatibility with older C programs the standard takes an empty list as an old-style declaration, and turns off all argument list checking; the word void must be used for an explicitly empty list. We will discuss this further in Chapter 4. 
由于特殊版本的 `getline` 和 `copy` 没有参数，从逻辑上讲，文件开头的原型似乎应该是 `getline()` 和 `copy()`。但为了与较早的C程序兼容，标准把空列表当作旧式声明，并关闭所有参数列表检查；要表示显式的空参数列表，必须使用 `void` 一词。第4章将进一步讨论这个问题。

You should note that we are using the words definition and declaration carefully when we refer to external variables in this section."Definition" refers to the place where the variable is created or assigned storage;"declaration" refers to places where the nature of the variable is stated but no storage is allocated. 
你应该注意到，本节在谈论外部变量时，我们仔细区分了“定义”与“声明”这两个词。**“定义”指的是变量被创建或被分配存储的地方**；**“声明”指的是说明变量性质但未分配存储的地方**。

By the way, there is a tendency to make everything in sight an extern variable because it appears to simplify communications - argument lists are short and variables are always there when you want them. But external variables are always there even when you don't want them. Relying too heavily on external variables is fraught with peril since it leads to programs whose data connections are not all obvious - variables can be changed in unexpected and even inadvertent ways, and the program is hard to modify. The second version of the longest-line program is inferior to the first, partly for these reasons, and partly because it destroys the generality of two useful functions by writing into them the names of the variables they manipulate. 
顺便说一下，有一种把所有变量都做成外部变量的倾向，因为它似乎能简化通信——参数列表变短了，变量随叫随到。但外部变量即使在你不需要的时候也一直在那里。过分依赖外部变量充满风险：它会导致程序的数据联系不那么一目了然——变量可能被意想不到地甚至无意中改变，程序也难以修改。最长行程序的第二个版本不如第一个版本，部分原因就在于此，另一部分原因是它把所操作的变量名写死在函数里，破坏了两个有用函数的通用性。

At this point we have covered what might be called the conventional core of C. With this handful of building blocks, it's possible to write useful programs of considerable size, and it would probably be a good idea if you paused long enough to do so. These exercises suggest programs of somewhat greater complexity than the ones earlier in this chapter. 
到这里，我们已经讲完了可以称为C语言传统核心的内容。有了这几个积木，就可以写出相当规模的有用程序了，停一下来动手实践，多半是个好主意。下面的练习所建议的程序，比本章前面的程序复杂一些。

Exercise 1-20. Write a program detab that replaces tabs in the input with the proper number of blanks to space to the next tab stop. Assume a fixed set of tab stops, say every n columns. Should n be a variable or a symbolic parameter? 
练习1-20. 编写程序 `detab`，把输入中的制表符替换成合适数目的空格，使空格充满到下一个制表位。假定制表位是一组固定位置，比如每 n 列一个。`n` 应该是变量还是符号参数？

Exercise 1-21. Write a program entab that replaces strings of blanks by the minimum number of tabs and blanks to achieve the same spacing. Use the same tab stops as for detab. When either a tab or a single blank would suffice to reach a tab stop, which should be given preference? 
练习1-21. 编写程序 `entab`，把空格串替换为达到同样间隔所需的最少数目的制表符和空格。使用与 `detab` 相同的制表位。当制表符或单个空格都能到达下一个制表位时，应优先使用哪一个？

Exercise 1-22. Write a program to"fold" long input lines into two or more shorter lines after the last non-blank character that occurs before the n-th column of input. Make sure your program does something intelligent with very long lines, and if there are no blanks or tabs before the specified column. 
练习1-22. 编写一个程序，把较长的输入行“折行”为两行或多行更短的行，折行位置在输入的第 n 列之前的最后一个非空格字符之后。确保程序对很长的输入行，以及指定列之前没有空格或制表符的情况，都能做出合理的处理。

Exercise 1-23. Write a program to remove all comments from a C program. Don't forget to handle quoted strings and character constants properly. C comments don't nest. 
练习1-23. 编写一个程序，删除C程序中的所有注释。不要忘记正确处理带引号的字符串和字符常量。C注释不嵌套。

Exercise 1-24. Write a program to check a C program for rudimentary syntax errors like unmatched parentheses, brackets and braces. Don't forget about quotes, both single and double, escape sequences, and comments. (This program is hard if you do it in full generality.) 
练习1-24. 编写一个程序，检查C程序中的基本语法错误，如不配对的圆括号、方括号和花括号。不要忘记单引号和双引号、转义序列以及注释。（如果要做得全面，这会是个难题。）
