# Java
Java是一门通用的、基于类的、面向对象的编程语言，同时它也是一款跨平台的软件，能够实现“一次编写，到处运行”。由Sun Microsystems公司于1995年推出，现归属于甲骨文公司（Oracle）。Java语言的设计理念紧紧围绕“一次编写，到处运行”的跨平台特性，依托Java虚拟机实现对底层硬件架构与操作系统差异的屏蔽与抽象兼容。Java是一种静态类型、以面向对象为核心特征的编程语言，摒弃了C++中复杂的指针运算和多重继承概念，引入了自动内存管理机制，具有功能强大、简单易用、安全性高等特征。
Java技术体系主要由Java编程语言、Java虚拟机（JVM）及Java应用程序接口（API）三部分核心组件构成，并根据应用场景划分为Java SE（标准版）、Jakarta EE（企业版）及Java ME（微型版）三大平台。
## JDK
JDK（JavaDevelopment Kit）是Oracle公司开发的Java语言软件开发工具包，2024年更新至JDK 23版本。其核心包含Java运行环境（JVM及系统类库）及编译器（javac）、打包工具（jar）等开发工具，支持Java SE（标准版）、Jakarta EE（企业版）和Java ME（移动版）平台开发。JDK需配置JAVA_HOME、PATH及CLASSPATH环境变量以运行Java程序，Windows与Linux系统均需通过命令行工具实现编译和测试。自1996年发布以来，JDK逐步引入Servlet、JSP等技术标准。2021年Oracle宣布从JDK 17开始提供免费版本，JDK 21新增虚拟线程、结构化并发预览等特性。JDK 25包含模块导入声明、基元类型模式支持等18项增强功能，提供至少8年长期支持服务至2033年9月，新增内存结构优化与CPU时间分析工具。Oracle每6个月更新一次Java版本，持续扩展AI功能与安全性支持。

JDK与JRE  
● JDK (Java Development Kit)：Java开发工具包，包含编译器（javac）、调试器、文档生成器等开发工具，以及完整的JRE。  
● JRE (Java Runtime Environment)：传统上Java运行环境可区分为JRE与JDK；在现代 Java 发行体系中，开发与部署通常围绕 JDK 展开，独立 JRE 的角色已显著弱化。

集成开发环境  
随着技术的发展，Java开发已从早期的文本编辑器转向功能强大的集成开发环境（IDE）：  
● IntelliJ IDEA：当前主流的Java集成开发环境之一，提供强大的代码智能提示、重构和调试功能。  
● Eclipse：开源且生态丰富的IDE，拥有大量插件支持。  
● Visual Studio Code：轻量级代码编辑器，通过插件支持Java开发，在云原生开发中日益流行。

JDK的重要性  
没有JDK的话，无法编译Java程序（指java源码 . java 文件），如果想只运行Java程序（指 class 或 jar 或其它归档文件) 。

JDK和JRE是什么关系？  
JDK，Java开发工具包；JRE，Java运行时环境；更通俗的解释就是说，只要开发Java程序，就需要下载和安装该软件，对于开发人员来说，一旦开发完Java程序之后，也是要运行并且测试的，因此JDK和JRE是一个包含关系。

JDK包含的基本组件  
javac – [编译器](https://cloud.tencent.com/developer/techpedia/1908?from_column=20065&from=20065)，将源程序转成字节码  
jar – 打包工具，将相关的类文件打包成一个文件  
javadoc – 文档生成器，从源码注释中提取文档  
jdb – debugger，查错工具  
java – 运行编译后的java程序（.class后缀的）  
appletviewer：[小程序](https://cloud.tencent.com/product/tcb?from_column=20065&from=20065)浏览器，一种执行HTML文件上的Java小程序的Java浏览器  
Javah：产生可以调用Java过程的C/C++过程，或建立能被Java程序调用的C/C++过程的头文件  
Javap：Java反汇编器，显示编译类文件中的可访问功能和数据，同时显示字节代码含义  
Jconsole: Java进行系统调试和监控的工具  

### jdk安装
环境变量配置
|变量名称|---|变量值|
|---|---|---|
|JAVA_HOME|JDK安装路径（最好不要带中文）|C:\Program Files\Java\jdk1.8.0_211|
|Path|新建变量或使用系统变量|%JAVA_HOME%\bin 和 %JAVA_HOME%\jre\bin（JDK 9 及以上没有jre目录，无需配置）|
|CLASSPATH（可选）|JDK 1.5 之前必须配置，需包含当前目录、工具包及运行库路径|.;%JAVA_HOME%\lib\tools.jar;%JAVA_HOME%\lib\dt.jar;%JAVA_HOME%\bin|

#### 各版本情况对比
|版本|是否自带JRE目录|是否需要额外配置|环境变量|
|---|---|---|---|
|JDK 8 及更早|有独立 JRE 目录|需分别配置 JDK 和 JRE 路径|---|
|JDK 9 及以上|无独立 JRE 目录|只需配置 JDK 的 JAVA_HOME 和 Path|---|
|JDK 11 之后|无独立 JRE 目录|连 CLASSPATH 也不需要手动配置了，环境配置比旧版本简单很多|---|

# FAQ
## 1. 为什么没有 JRE 目录？
JDK 9 之后（包括现在主流的 JDK 11、17、21），‌不再自带独立的 JRE 目录，这是正常现象，不是安装错误‌。JDK 本身就包含了完整的运行时环境，直接配置 JAVA_HOME 和 PATH 指向 JDK 的 bin 目录就能正常编译和运行 Java 程序。‌‌  
从 JDK 9 开始，Java 引入了模块化系统，运行时组件被重构为模块。JDK 本身就是一个完整的“超级 JRE”，运行时能力已集成在其中，不再单独提供独立的 JRE 子目录。你执行 java 命令时，调用的是 JDK 目录下 bin 文件夹里的 java.exe，它会自动从 JDK 自带的模块库中加载所需模块。‌‌  
 1. 环境变量怎么配？   
‌只要配置 JDK 的即可，不需要再配置 JRE 路径‌：  
‌JAVA_HOME‌：指向 JDK 安装根目录，例如 C:\Program Files\Java\jdk-17.0.1。  
‌Path‌：添加 %JAVA_HOME%\bin。‌‌  
> ⚠️ 不要添加 %JAVA_HOME%\jre\bin 这个路径，因为 jre 目录根本不存在，添加后会报“找不到路径”的错误。现代 IDE（如 IntelliJ IDEA、Eclipse）都只需要识别 JDK 根目录即可正常工作。‌

 2. 如果确实需要 JRE 目录怎么办？  
某些老旧软件或脚本会硬编码检查 jre\bin\java.exe 这样的路径，这时可以用 JDK 自带的 jlink 工具手动生成 JRE：‌‌   
‌1、以管理员身份‌打开命令提示符或 PowerShell。  
2、切换到 JDK 安装目录，例如 cd "C:\Program Files\Java\jdk-17.0.1"。  
3、执行以下命令：‌‌  
bin\jlink.exe --module-path jmods --add-modules java.desktop --output jre  
执行成功后，JDK 目录下会生成一个 jre 文件夹。这个命令创建的是包含常用模块的标准 JRE；如果你只需要最小化运行时，可以把 java.desktop 换成 java.base（生成的体积更小，约 40MB）。‌‌

## 2. jdk什么时候需要配置classpath？

在现代 Java 开发中，绝大多数场景下已经不再需要手动配置 CLASSPATH 环境变量。但了解它的历史背景和极少数特殊场景，有助于你更好地理解 Java 的类加载机制。  
以下是关于何时需要配置 CLASSPATH 的详细说明：  
 1. 现代开发：通常不需要配置  
自 JDK 1.5 起，JVM 默认会将当前目录（.）加入类路径，并自动加载核心类库（如 rt.jar 和 tools.jar）。而在 JDK 9 引入模块系统（Module System）后，CLASSPATH 的作用被进一步弱化，逐渐被 module-path 取代。  
IDE 与构建工具接管：现代 IDE（如 IntelliJ IDEA、Eclipse）和构建工具（如 Maven、Gradle）会自动管理项目的类路径和依赖，开发者无需手动干预。  
直接运行 JAR 包：使用 java -jar app.jar 运行程序时，JVM 会自动解析 JAR 包内的 MANIFEST.MF 文件来寻找主类和依赖，完全忽略环境变量中的 CLASSPATH。  
 2. 历史遗留：JDK 1.5 之前必须配置  
如果你在使用非常古老的 Java 版本（JDK 1.4 及更早版本），则必须手动配置 CLASSPATH。  
在那个时代，如果不显式配置，JRE 无法自动在当前目录查找 .class 文件。  
必须将当前目录（.）以及 JDK 自带的 dt.jar 和 tools.jar 加入 CLASSPATH，否则连基本的编译和运行都会失败。  
 3. 特殊场景：命令行手动操作时可能需要  
在现代 JDK 环境下，只有在纯命令行手动编译和运行，且涉及外部依赖时，才需要临时指定类路径（通常推荐使用命令行参数 -classpath 或 -cp，而不是修改全局环境变量）：  
手动编译带第三方库的代码：例如 javac -classpath libs/mylib.jar MyApp.java。  
手动运行多 JAR 包程序：例如 java -classpath "lib/*:app.jar" MainClass。  
> ⚠️ 强烈不建议配置全局 CLASSPATH 环境变量
在现代开发中，强烈建议跳过 CLASSPATH 环境变量的新建或编辑操作。盲目配置全局 CLASSPATH 会带来以下风险：
类路径污染：全局变量会影响所有 Java 程序，容易导致多项目间的依赖冲突或版本冲突。
掩盖核心类：不当的路径配置可能导致 JDK 自带的核心类被意外遮蔽，引发难以排查的异常。
反模式：全局 CLASSPATH 仅在命令行既没有 -cp 参数，也没有使用 -jar 模式时才会生效，这属于已被淘汰的遗留机制。  
总结：配置 JDK 环境变量时，只需配置 JAVA_HOME 和 Path 即可。遇到类路径问题，请优先交由 IDE、Maven/Gradle 管理，或在命令行中使用 -cp 参数显式指定，切勿修改全局 CLASSPATH 环境变量。