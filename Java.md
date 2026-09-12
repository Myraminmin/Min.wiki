# Java
&nbsp;&nbsp;&nbsp;&nbsp;Java是一门通用的、基于类的、面向对象的编程语言，同时它也是一款跨平台的软件，能够实现“一次编写，到处运行”。由Sun Microsystems公司于1995年推出，现归属于甲骨文公司（Oracle）。Java语言的设计理念紧紧围绕“一次编写，到处运行”的跨平台特性，依托Java虚拟机实现对底层硬件架构与操作系统差异的屏蔽与抽象兼容。Java是一种静态类型、以面向对象为核心特征的编程语言，摒弃了C++中复杂的指针运算和多重继承概念，引入了自动内存管理机制，具有功能强大、简单易用、安全性高等特征。
Java技术体系主要由Java编程语言、Java虚拟机（JVM）及Java应用程序接口（API）三部分核心组件构成，并根据应用场景划分为Java SE（标准版）、Jakarta EE（企业版）及Java ME（微型版）三大平台。
## JDK
&nbsp;&nbsp;&nbsp;&nbsp;JDK（JavaDevelopment Kit）是Oracle公司开发的Java语言软件开发工具包，2024年更新至JDK 23版本。其核心包含Java运行环境（JVM及系统类库）及编译器（javac）、打包工具（jar）等开发工具，支持Java SE（标准版）、Jakarta EE（企业版）和Java ME（移动版）平台开发。JDK需配置JAVA_HOME、PATH及CLASSPATH环境变量以运行Java程序，Windows与Linux系统均需通过命令行工具实现编译和测试。自1996年发布以来，JDK逐步引入Servlet、JSP等技术标准。2021年Oracle宣布从JDK 17开始提供免费版本，JDK 21新增虚拟线程、结构化并发预览等特性。JDK 25包含模块导入声明、基元类型模式支持等18项增强功能，提供至少8年长期支持服务至2033年9月，新增内存结构优化与CPU时间分析工具。Oracle每6个月更新一次Java版本，持续扩展AI功能与安全性支持。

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

# apache tomcat
&nbsp;&nbsp;&nbsp;&nbsp;Apache是普通服务器，本身只支持html即普通网页。不仅可以通过插件支持php,还可以与Tomcat连通(单向Apache连接Tomcat,就是说通过Apache可以访问Tomcat资源。反之不然)。  
&nbsp;&nbsp;&nbsp;&nbsp;Apache只支持静态网页，但像php,cgi,jsp等动态网页就需要Tomcat来处理。 Tomcat是由Apache软件基金会下属的Jakarta项目开发的一个Servlet容器，按照Sun Microsystems提供的技术规范，实现了对Servlet和JavaServer Page（JSP）的支持，并提供了作为Web服务器的一些特有功能，如Tomcat管理和控制平台、安全域管理和Tomcat阀等。由于Tomcat本身也内含了一个HTTP服务器，它也可以被视作一个单独的Web服务器。但是，不能将 Tomcat 和 Apache Web 服务器混淆，Apache Web Server 是一个用 C 语言实现的 HTTP web server；这两个 HTTP web server 不是捆绑在一起的。Apache Tomcat 包含了一个配置管理工具，也可以通过编辑 XML 格式的配置文件来进行配置。
&nbsp;&nbsp;&nbsp;&nbsp;Apache，nginx，tomcat并称为网页服务三剑客，可见其应用度之广泛。  

**主要区别**   
&nbsp;&nbsp;&nbsp;&nbsp;Apache是web服务器，Tomcat是应用（java）服务器，它只是一个servlet容器，是Apache的扩展。 Apache和Tomcat都可以做为独立的web服务器来运行，但是Apache不能解释java程序（jsp,servlet）。  
&nbsp;&nbsp;&nbsp;&nbsp;两者都是一种容器，只不过发布的东西不同：Apache是html容器，功能像IIS一样；Tomcat是jsp/servlet容器，用于发布jsp及java的，类似的有IBM的websphere、BEA的Weblogic，sun的JRun等等。  
&nbsp;&nbsp;&nbsp;&nbsp;打个比方：Apache是一辆卡车，上面可以装一些东西如html等。但是不能装水，要装水必须要有容器（桶），Tomcat就是一个桶（装像Java这样的水），而这个桶也可以不放在卡车上。  
&nbsp;&nbsp;&nbsp;&nbsp;Apache是世界使用排名第一的Web服务器。它可以运行在几乎所有广泛使用的计算机平台上。  
&nbsp;&nbsp;&nbsp;&nbsp;Apache 源于 NCSAhttpd服务器，经过多次修改，成为世界上最流行的Web服务器软件之一。Apache取自“a patchy server”的读音，意思是充满补丁的服务器，因为它是自由软件，所以不断有人来为它开发新的功能、新的特性、修改原来的缺陷。Apache的特点是简单、速度快、性能稳定，并可做代理服务器来使用。Apache对Linux的支持相当完美。

**产品**  
&nbsp;&nbsp;&nbsp;&nbsp;Apache有多种产品，可以支持SSL技术，支持多个虚拟主机。Apache是以进程为基础的结构，进程要比线程消耗更多的系统开销，不太适合于多处理器环境，因此，在一个Apache Web站点扩容时，通常是增加服务器或扩充群集节点而不是增加处理器。Apache仍然是世界上用的最多的Web服务器，市场占有率达60%左右。世界上很多著名的Yahoo!、W3 Consortium、Financial Times等都是Apache的产物，它的成功之处主要在于它的源代码开放、有一支开放的开发队伍、支持跨平台的应用（可以运行在几乎所有的Unix、 Windows、Linux系统平台上）以及它的可移植性等方面。  
&nbsp;&nbsp;&nbsp;&nbsp;Apache的诞生极富有戏剧性。当NCSA WWW服务器项目停顿后，那些使用NCSA WWW服务器的人们开始交换他们用于该服务器的补丁程序，他们也很快认识到成立管理这些补丁程序的论坛是必要的。就这样，诞生了Apache Group，后来这个团体在NCSA的基础上创建了Apache。如果你准备选择Web服务器，毫无疑问Apache是你的最佳选择。

**测评**  
&nbsp;&nbsp;&nbsp;&nbsp;Tomcat是一个开放源代码、运行servlet和JSP Web应用软件的基于Java的Web应用软件容器。Tomcat Server是根据servlet和JSP规范进行执行的，因此我们就可以说Tomcat Server也实行了Apache-Jakarta规范且比绝大多数商业应用软件服务器要好。  
&nbsp;&nbsp;&nbsp;&nbsp;Tomcat是Java Servlet 2.2和JavaServer Pages 1.1技术的标准实现，是基于Apache许可证下开发的自由软件。Tomcat是完全重写的Servlet API 2.2和JSP 1.1兼容的Servlet/JSP容器。Tomcat使用了JServ的一些代码，特别是Apache服务适配器。随着Catalina Servlet引擎的出现，Tomcat第四版号的性能得到提升，使得它成为一个值得考虑的Servlet/JSP容器，因此许多WEB服务器都是采用Tomcat。
**JSP=Java Server Pages (Java服务器网页)  
**ASP=Active Server Pages (活动服务器网页)  
**CGI=Common Gateway Interface (通用网关接口)  
**J2EE=Java 2 Platform, Enterprise Edition (Java2平台,企业版)  
**XML=eXtensible Markup Language (扩展标记语言)  
**IIS=Internet Information Server (互联网信息服务器)  

# Maven
&nbsp;&nbsp;&nbsp;&nbsp;Maven是由Apache软件基金会开发的跨平台项目管理工具软件，基于Apache License 2.0协议发布。其需JDK 8+运行环境。最新版本为3.9.3版。该工具起源于Jakarta Turbine项目的构建标准化需求，名称取自意第绪语“知识的积累”，旨在解决Ant构建脚本差异化及JAR文件共享问题。
&nbsp;&nbsp;&nbsp;&nbsp;Maven通过项目对象模型(POM)实现项目构建、依赖管理和文档生成，提供标准化的生命周期流程（clean/default/site）及常用命令如mvn compile、mvn install等操作。其采用集中式信息管理机制，通过预定义构建规则简化项目配置，支持本地仓库依赖共享，核心功能包括构建生命周期定义、插件系统扩展及自动化依赖下载。该工具被广泛应用于Apache Jakarta项目及企业级Java项目开发，同时也支持Kotlin、Scala等其他基于JVM的语言，支持多模块项目管理。其3.x版本在保持与Maven 2向后兼容性的基础上优化了性能与可用性，但自3.9.x版本起开始切断与Maven 2的向后兼容性，为Maven 4铺平道路。

**核心概念速览：**  
POM（Project Object Model）：项目的"身份证"，所有配置都写在一个 pom.xml 文件中，包括项目信息、依赖、插件等  
依赖管理：声明需要的第三方库，Maven 自动从远程仓库下载到本地，无需手动拷贝 jar  
构建生命周期：clean -> compile -> test -> package -> install，一条命令走到底  
仓库体系：本地仓库 + 中央仓库（Maven Central）+ 自定义私服，层层缓存  
约定优于配置：如果你遵循 Maven 默认的目录结构，很多配置可以直接省略  

maven目录结构如下：  
maven/  
  bin/           <- mvn 命令所在  
  boot/          <- 类加载器  
  conf/          <- 全局配置 setting.xml  
  lib/           <- Maven 自身依赖  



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

## 3. tomcat需要配置环境变量吗？
关于 Tomcat 是否需要配置环境变量，答案是：JAVA_HOME 是必须配置的，而 CATALINA_HOME 则视具体场景而定。  
以下是详细的配置要求与说明：  
 1. 必须配置的环境变量
JAVA_HOME：这是绝对必要的。因为 Tomcat 自身是由 Java 编写的，其启动过程需要调用 JDK 中的工具（如 javac、java）并依赖 JRE 运行时库。如果缺失此变量或指向了 JRE 而非 JDK，会导致 Tomcat 无法启动或 JSP 页面编译失败。  
PATH：强烈建议配置。在 Linux 环境下，需将 $JAVA_HOME/bin 和 $CATALINA_HOME/bin 加入 PATH；在 Windows 环境下，需将 %JAVA_HOME%\bin 和 %CATALINA_HOME%\bin 加入 PATH。这能确保你在任何目录下都能直接识别和执行 java、startup、shutdown 等命令。  
 2. 视情况配置的环境变量
CATALINA_HOME：通常不需要显式配置，但在特定场景下必须配置。  
不需要配置的情况：当你直接使用 Tomcat 自带的启动脚本（如 startup.bat 或 startup.sh）时，脚本会自动根据当前所在目录推导并默认设置 CATALINA_HOME。  
必须配置的情况：  
多实例部署：当你使用同一套 Tomcat 二进制文件运行多个 Tomcat 实例时，必须显式配置 CATALINA_HOME（指向核心二进制目录）和 CATALINA_BASE（指向各个实例的配置目录）。  
注册为系统服务：在 Linux 下使用 Systemd 配置开机自启，或在 Windows 下将 Tomcat 注册为后台服务时，必须在服务配置文件中显式声明 CATALINA_HOME，否则服务将无法定位核心组件。  
非标准目录启动：如果在非 Tomcat 根目录下直接运行启动脚本，显式配置可以避免脚本因“自动推导模式”向上回溯目录而意外触发其他版本 Tomcat 的启动。  
 3. 配置规范与注意事项
路径要求：无论是 JAVA_HOME 还是 CATALINA_HOME，其指向的安装路径都必须是纯英文、无空格、无特殊符号的目录，且末尾不能包含 bin 目录或反斜杠。  
大小写敏感：Windows 系统对环境变量名大小写不敏感，但 Linux/macOS 严格区分大小写，因此在跨平台部署时，请务必保持全大写书写规范（即 CATALINA_HOME）。  

总结：对于日常开发和单机测试，你只需要确保 JAVA_HOME 配置正确即可；如果是生产环境、多实例部署或需要配置为系统服务，则建议将 CATALINA_HOME 也显式配置到系统环境变量中。  

## 4. tomcat启动闪退
编辑startup.bat，往第一行添加以下内容
SET JAVA_HOME=C:Program FilesJavajdk1.8.0_271（Java-JDK路径）  
SET TOMCAT_HOME=D:Program Filesapache-tomcat-8.5.60（tomcat路径）  
<img width="1425" height="740" alt="image" src="https://github.com/user-attachments/assets/13f53974-0646-4c55-bd72-5c1d86f9fca5" />  
shutdown.bat跟startup.bat一样修改添加以下


