---
pkm_id: "n_1a2a693ef2c"
title: command-java
tags:
  - note
date: 2026-12-01
comment:
---

# java 命令

> 在 Maven、Gradle 和 AI 的时代，java 命令同样不用背参数，但几个概念必须清楚，因为构建工具最终只是替你打出一个 jar，真正把程序跑起来的还是 java：`-cp`（类路径）决定它到哪找类和依赖、命令后面跟的是「类名」而不是文件路径、类的全限定名必须和包名目录对应、`-jar` 跑的是 jar 里 MANIFEST 指定的 Main-Class、`-D` 设置的系统属性在启动那一刻就生效。Maven 打包之后执行的是 `java -jar xxx.jar`，排查线上问题时用的也是 `java -version`、`-cp`、`-D` 这些参数；AI 能帮你补全启动命令，但判断「为什么报 ClassNotFoundException」「为什么 NoClassDefFoundError」还是得靠你自己。所以结论是：把 java 命令当成理解「程序怎么被启动」的入口，记住**类名**、**类路径**和 **-jar** 这三件事就够了，其余的交给工具和 AI。

## Hello World中的java命令细节

这里有一个非常重要的步骤：首先在DOS命令窗口中将路径切换到class文件所在位置。

然后执行以下命令：

```bash
java 类名
```

运行Java程序需要使用的命令是：java

java命令怎么用？java命令后面跟的是"类名"，而不是文件的路径。

什么是类名：A.class则类名为A；B.class则类名为B；HelloWorld.class则类名为HelloWorld

运行成功后，会打印一句话。

## java 详细介绍

```shell
java -help
```

```shell
# 说明：下面是 java -help 的原始输出，前面带 # 的行是中文解释

# 【启动方式 1】运行一个已经编译好的类（最常用的用法）
Usage: java [options] <mainclass> [args...]
           (to execute a class)

# 【启动方式 2】运行可执行 jar 包（jar 的 MANIFEST 里指定了 Main-Class）
   or  java [options] -jar <jarfile> [args...]
           (to execute a jar file)

# 【启动方式 3】运行模块系统中的主类（Java 9+）
   or  java [options] -m <module>[/<mainclass>] [args...]
       java [options] --module <module>[/<mainclass>] [args...]
           (to execute the main class in a module)

# 【启动方式 4】直接运行单个 .java 源文件，不用先 javac 编译（Java 11+）
   or  java [options] <sourcefile> [args]
           (to execute a single source-file program)

# main 类、源文件、-jar、-m 后面跟的内容，最终都会作为参数传给 main 方法
 Arguments following the main class, source file, -jar <jarfile>,
 -m or --module <module>/<mainclass> are passed as the arguments to
 main class.

# 二、可选参数
 where options include:

    # 类搜索路径：到哪些目录 / JAR / ZIP 里找 .class 文件；三种写法完全等价，平时写 -cp 即可
    -cp <class search path of directories and zip/jar files>
    -classpath <class search path of directories and zip/jar files>
    --class-path <class search path of directories and zip/jar files>
                  A ; separated list of directories, JAR archives,
                  and ZIP archives to search for class files.

    # 模块路径：每个目录都是一个「模块目录」，模块系统从这里找模块
    -p <module path>
    --module-path <module path>...
                  A ; separated list of directories, each directory
                  is a directory of modules.

    # 用这里找到的模块，替换运行镜像里可升级的模块（如 java.xml 这类）
    --upgrade-module-path <module path>...
                  A ; separated list of directories, each directory
                  is a directory of modules that replace upgradeable
                  modules in the runtime image

    # 除初始模块外，额外解析这些根模块；也可以填 ALL-DEFAULT / ALL-SYSTEM / ALL-MODULE-PATH
    --add-modules <module name>[,<module name>...]
                  root modules to resolve in addition to the initial module.
                  <module name> can also be ALL-DEFAULT, ALL-SYSTEM,
                  ALL-MODULE-PATH.

    # 允许指定模块执行受限的本地操作（JDK 新的 native access 机制，不写会报警告）
    --enable-native-access <module name>[,<module name>...]
                  modules that are permitted to perform restricted native operations.
                  <module name> can also be ALL-UNNAMED.

    # 列出所有可观察到的模块，然后退出
    --list-modules
                  list observable modules and exit

    # 描述一个模块的细节，然后退出（注意：这个 -d 不是 javac 指定输出目录的 -d）
    -d <module name>
    --describe-module <module name>
                  describe a module and exit

    # 只创建虚拟机、加载主类，但不执行 main 方法；常用来自检命令行和模块配置是否合法
    --dry-run     create VM and load main class but do not execute main method.
                  The --dry-run option may be useful for validating the
                  command-line options such as the module system configuration.

    # 校验模块路径上的所有模块，然后退出；用来排查模块冲突、模块损坏
    --validate-modules
                  validate all modules and exit
                  The --validate-modules option may be useful for finding
                  conflicts and other errors with modules on the module path.

    # 设置系统属性，代码里用 System.getProperty("name") 读取，例如 -Dfile.encoding=UTF-8
    -D<name>=<value>
                  set a system property

    # 打开某个子系统的详细输出：class（类加载）/ module（模块）/ gc（垃圾回收）/ jni
    -verbose:[class|module|gc|jni]
                  enable verbose output for the given subsystem

    # 打印版本后退出：-version 输出到错误流（stderr），--version 输出到标准输出（stdout）
    -version      print product version to the error stream and exit
    --version     print product version to the output stream and exit
    # 打印版本后继续运行（不退出）
    -showversion  print product version to the error stream and continue
    --show-version
                  print product version to the output stream and continue

    # 启动时打印模块解析过程，方便排查模块依赖问题
    --show-module-resolution
                  show module resolution output during startup

    # 帮助：-h / -help / -? 输出到错误流，--help 输出到标准输出
    -? -h -help
                  print this help message to the error stream
    --help        print this help message to the output stream
    # 扩展选项帮助，也就是平时说的 java -X
    -X            print help on extra options to the error stream
    --help-extra  print help on extra options to the output stream

    # 断言开关：-ea 开启（可限定包或类），-da 关闭；-esa / -dsa 是针对系统类的
    -ea[:<packagename>...|:<classname>]
    -enableassertions[:<packagename>...|:<classname>]
                  enable assertions with specified granularity
    -da[:<packagename>...|:<classname>]
    -disableassertions[:<packagename>...|:<classname>]
                  disable assertions with specified granularity
    -esa | -enablesystemassertions
                  enable system assertions
    -dsa | -disablesystemassertions
                  disable system assertions

    # 加载原生 agent 库：-agentlib 按库名找，-agentpath 按完整路径找，例如 -agentlib:jdwp 是调试
    -agentlib:<libname>[=<options>]
                  load native agent library <libname>, e.g. -agentlib:jdwp
                  see also -agentlib:jdwp=help
    -agentpath:<pathname>[=<options>]
                  load native agent library by full pathname
    # 加载 Java 语言 agent（一个 jar 包，走 java.lang.instrument），如 arthas、各类监控探针
    -javaagent:<jarpath>[=<options>]
                  load Java programming language agent, see java.lang.instrument

    # 启动时显示指定的闪屏图片
    -splash:<imagepath>
                  show splash screen with specified image
                  HiDPI scaled images are automatically supported and used
                  if available. The unscaled image filename, e.g. image.ext,
                  should always be passed as the argument to the -splash option.
                  The most appropriate scaled image provided will be picked up
                  automatically.
                  See the SplashScreen API documentation for more information

    # 从一个或多个参数文件里读取选项（@文件名）；-disable-@files 用来关闭这种展开
    @argument files
                  one or more argument files containing options
    -disable-@files
                  prevent further argument file expansion

    # 启用预览特性：只有加了它，依赖预览版语法或 API 的类才能运行
    --enable-preview
                  allow classes to depend on preview features of this release

# 长选项传参的两种写法：--name=value 或 --name value
To specify an argument for a long option, you can use --<name>=<value> or
--<name> <value>.
```