---
pkm_id: "n_1a2a693ef2e"
title: command-javadoc
tags:
  - note
date: 2026-11-30
comment:
---

# JavaDoc命令

## javadoc

基本语法

```bash
javadoc [选项] [包名] [源文件]
```

常用选项

```bash
-d <directory>      # 指定输出目录
-author             # 包含@author信息
-version            # 包含@version信息
-encoding <编码>    # 指定源文件编码
-windowtitle <文本> # 浏览器窗口标题
-doctitle <HTML>    # 文档标题
```

案例演示

```bash
# 创建文档目录
mkdir doc

# 示例：为单个文件生成文档
javadoc -d ./doc -author -version Student.java

# 示例：为包生成文档
javadoc -d ./doc -author -version com.example.util

# 示例：指定编码（处理中文）
javadoc -d ./doc -author -version -encoding UTF-8 Student.java

# 示例：生成文档
javadoc -d ./doc \
        -author \
        -version \
        -windowtitle "学生管理系统API" \
        -doctitle "<h1>学生管理系统</h1>" \
        Student.java Course.java Teacher.java

# 查看文档
open ./doc/index.html  # Mac
# 或
start ./doc/index.html # Windows
```

---
## javadoc现在的意义

> **非web 的 Maven 项目，Javadoc 反而更有用、更自动。**

你写一个给同事/其他团队用的工具类 JAR，没有 Swagger 可用（不是 Web 项目），Javadoc 就是**唯一的 API 文档**。对方在 IDE 里引入你的 JAR，写代码时鼠标悬浮在方法上，看到的就是你写的 Javadoc。这是它的主场。

Maven 生态对 Javadoc 的支持是深度内置的：

一、标准做法：发布三个 JAR（发一个库到仓库（公司私服 Nexus，或 Maven Central），业界惯例是三件套）

| 产物 | 作用 |
|---|---|
| `xxx.jar` | 字节码本体 |
| `xxx-sources.jar` | 源码，IDE 里可以看代码 |
| `xxx-javadoc.jar` | 文档，IDE 悬浮提示直接展示 |

**关键点**：对方 IDE（IDEA/Eclipse）引入你的 JAR 后，会自动下载并关联 `xxx-javadoc.jar`。对方根本不用打开什么文档网站，写 `yourUtil.doSomething()` 时悬浮提示直接出来——**这就是 Javadoc 的交付方式，全自动**。

二、Maven Central 强制要求

如果你的库要发布到 Maven Central，**`-javadoc.jar` 和 `-sources.jar` 是硬性要求**，没有就不给发。这不是“推荐”，是门槛。

三、配置一次，终身自动

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-javadoc-plugin</artifactId>
    <executions>
        <execution>
            <id>attach-javadocs</id>
            <goals>
                <goal>jar</goal>
            </goals>
        </execution>
    </executions>
</plugin>
```
之后每次 `mvn package` / `mvn deploy`，Javadoc JAR 自动生成、自动附上。你之前问的命令行选项，全在这里的 `<configuration>` 里配置，配一次就不用再碰。
