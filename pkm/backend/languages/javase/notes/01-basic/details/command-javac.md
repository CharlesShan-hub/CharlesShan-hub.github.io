---
pkm_id: "n_1a2a693ef2d"
title: command-javac
tags:
  - note
date: 2026-12-01
comment:
---

# javac命令

> 在 Maven、Gradle 和 AI 的时代，没必要把上面这张选项表背下来，但 javac 的少数几个概念还是要懂，因为这些概念并不会因为你用了构建工具就消失：`-cp` 决定编译器能不能找到依赖的类、`-d` 决定 class 输出到哪、包名和目录结构必须对应、`-encoding` 和 `--release` 决定源码按什么编码和版本编译。Maven 只是替你把几十个参数拼成一条 javac 命令，构建失败时抛出来的仍然是 javac 的报错；AI 能帮你生成或解释命令，但判断「为什么找不到符号」「为什么这个 class 版本不对」还是要靠你自己。所以结论是：把 javac 当作理解编译流程的入口，记住上面这几个参数就够了，其余的交给人、工具和 AI。

## 快速入门

使用javac命令进行编译。javac命令是Java编译器命令，用于将Java源代码文件编译成Java字节码文件。下面是javac命令的详细用法：

基本用法：

```bash
javac [options] [source files]
```

其中，`[options]`表示编译选项，`[source files]`表示要编译的Java源代码文件。

常用选项：

+ `-classpath <path>`：指定类路径，多个路径之间用分号（Windows）或冒号（Unix/Linux/Mac）分隔。
+ `-d <directory>`：指定输出目录，编译后的字节码文件将保存在该目录下。
+ `-verbose`：显示编译详细信息。
+ `-nowarn`：禁用警告信息。
+ `-source <version>`：指定源代码版本，例如1.8。
+ `-target <version>`：指定生成的字节码版本，例如1.8。
+ `-help`：显示帮助信息。

要点：**javac命令后面跟的是java源文件的路径。路径可以是绝对路径，也可以是相对路径。**

编译成功后会生成`.class`字节码文件。

## javac 详细介绍

```shell
javac -help
```

```shell
# 说明：下面是 javac -help 的原始输出，前面带 # 的行是中文解释

# 命令格式：javac [选项] 源文件...
Usage: javac <options> <source files>
# 可用选项如下：
where possible options include:

  # 从参数文件里读取选项和源文件名（@ 后面跟文件路径）
  @<filename>                  Read options and filenames from file

  # 传给注解处理器（annotation processor）的选项，key 由处理器自己定义
  -Akey[=value]                Options to pass to annotation processors

  # 除初始模块外，额外解析的根模块；填 ALL-MODULE-PATH 表示模块路径上的全部模块
  --add-modules <module>(,<module>)*
        Root modules to resolve in addition to the initial modules, or all modules
        on the module path if <module> is ALL-MODULE-PATH.

  # 覆盖引导类（bootstrap class）文件的位置
  --boot-class-path <path>, -bootclasspath <path>
        Override location of bootstrap class files

  # 指定到哪里找用户类文件和注解处理器，也就是平时说的「类路径」，最常用的是 -cp
  --class-path <path>, -classpath <path>, -cp <path>
        Specify where to find user class files and annotation processors

  # 指定生成的 .class 文件放在哪个目录（这就是 javac 真正的 -d，别和 java 的 -d 搞混）
  -d <directory>               Specify where to place generated class files

  # 编译时输出「哪里用了已过时（deprecated）API」的位置提示
  -deprecation
        Output source locations where deprecated APIs are used

  # 启用预览语言特性，必须和 -source 或 --release 一起用
  --enable-preview
        Enable preview language features. To be used in conjunction with either -source or --release.

  # 指定源文件的字符编码，如 -encoding UTF-8（中文乱码时常用）
  -encoding <encoding>         Specify character encoding used by source files

  # 覆盖 endorsed 标准目录（老机制，基本已废弃）
  -endorseddirs <dirs>         Override location of endorsed standards path

  # 覆盖安装扩展（extensions）目录（老机制，Java 9 后已废弃）
  -extdirs <dirs>              Override location of installed extensions

  # 生成全部调试信息（行号、局部变量、源文件名），配合调试器用
  -g                           Generate all debugging info
  # 只生成部分调试信息：lines 行号 / vars 局部变量 / source 源文件名
  -g:{lines,vars,source}       Generate only some debugging info
  # 完全不生成调试信息
  -g:none                      Generate no debugging info

  # 生成 JNI 用的本地头文件（native header），放到指定目录
  -h <directory>
        Specify where to place generated native header files

  # 打印帮助信息
  --help, -help, -?            Print this help message
  # 打印扩展选项的帮助，也就是 javac -X
  --help-extra, -X             Print help on extra options

  # 是否给「被间接引用到」的源文件也生成 .class
  -implicit:{none,class}
        Specify whether or not to generate class files for implicitly referenced files

  # 把参数直接传给运行 javac 的那个 JVM，例如 -J-Xmx512m 加大编译内存
  -J<flag>                     Pass <flag> directly to the runtime system

  # 限制可见模块的范围，只保留指定模块
  --limit-modules <module>(,<module>)*
        Limit the universe of observable modules

  # 只编译指定的模块（模块系统用法）
  --module <module>(,<module>)*, -m <module>(,<module>)*
        Compile only the specified module(s), check timestamps

  # 指定到哪里找应用模块（模块路径）
  --module-path <path>, -p <path>
        Specify where to find application modules

  # 编译多个模块时，到哪里找各个模块的源码
  --module-source-path <module-source-path>
        Specify where to find input source files for multiple modules

  # 指定正在编译的模块的版本号
  --module-version <version>
        Specify version of modules that are being compiled

  # 不输出警告信息
  -nowarn                      Generate no warnings

  # 为方法参数生成反射用的元数据（Spring 等框架靠反射取参数名时需要它）
  -parameters
        Generate metadata for reflection on method parameters

  # 控制注解处理：none 不处理 / only 只处理不编译 / full 处理和编译都做
  -proc:{none,only,full}
        Control whether annotation processing and/or compilation is done.

  # 指定要运行的注解处理器类名，跳过默认的自动发现
  -processor <class1>[,<class2>,<class3>...]
        Names of the annotation processors to run; bypasses default discovery process

  # 注解处理器所在的模块位置
  --processor-module-path <path>
        Specify a module path where to find annotation processors

  # 注解处理器的类路径
  --processor-path <path>, -processorpath <path>
        Specify where to find annotation processors

  # 检查用到的 API 是否在指定 profile（如 compact1/2/3）中可用
  -profile <profile>
        Check that API used is available in the specified profile

  # 按指定 Java SE 版本编译（推荐写法：同时约束源码语法、字节码版本并校验 API）
  --release <release>
        Compile for the specified Java SE release. Supported releases: 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17

  # 指定注解处理器生成的源文件放在哪个目录
  -s <directory>               Specify where to place generated source files

  # 源码语法兼容级别，如 -source 8，表示按 Java 8 语法编译
  --source <release>, -source <release>
        Provide source compatibility with the specified Java SE release. Supported releases: 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17

  # 指定到哪里找输入的源文件（编译时顺着依赖找 .java）
  --source-path <path>, -sourcepath <path>
        Specify where to find input source files

  # 覆盖系统模块的位置；写 none 表示不链接系统模块
  --system <jdk>|none          Override location of system modules

  # 生成适合哪个 Java SE 版本的字节码（class 文件版本）
  --target <release>, -target <release>
        Generate class files suitable for the specified Java SE release. Supported releases: 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17

  # 可升级模块（upgradeable modules）的位置
  --upgrade-module-path <path>
        Override location of upgradeable modules

  # 输出编译器正在做什么的详细过程（排查编译问题很有用）
  -verbose                     Output messages about what the compiler is doing

  # 显示 javac 版本信息
  --version, -version          Version information

  # 把警告当成错误处理，一有警告就终止编译
  -Werror                      Terminate compilation if warnings occur
```
