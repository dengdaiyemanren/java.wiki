## URL参考 ##
http://my.oschina.net/enyo/blog/369843

http://m.blog.csdn.net/blog/HelloXiaoYueYue/43306255
## 下载及安装 ##
### 下载 ###
http://gradle.org/gradle-download/


### 设置Home及path ###
> GRADLE_HOME = D:\gradle\gradle-2.9-bin\gradle-2.9

> Path = %GRADLE_HOME%\bin

## eclipse插件 ##
更新地址：(失效)
gradle - http://dist.springsource.com/release/TOOLS/update/e4.5/
更新图片：

更新地址2：
> http://marketplace.eclipse.org/content/gradle-ide-pack

## 生成eclipse工程 ##
> gradlew eclipse

## 错误 ##
bug解决参考：
http://blog.csdn.net/lonewolf521125/article/details/44851219
````java
repositories {
    jcenter {
        url "http://jcenter.bintray.com/"
    }
}

repositories {
    maven  {
        url "http://repo1.maven.org/maven2"
    }
}

````
````java
* Where:
Build file 'D:\project\java\jd-gui-master\build.gradle' line: 63

* What went wrong:
A problem occurred evaluating root project 'jd-gui'.
> Could not resolve all dependencies for configuration ':app:runtime'.
   > Could not download antlr4-runtime.jar (org.antlr:antlr4-runtime:4.5)
      > Could not get resource 'https://repo1.maven.org/maven2/org/antlr/antlr4-runtime/4.5/antlr4-runtime-4.5.jar'.
         > Could not GET 'https://repo1.maven.org/maven2/org/antlr/antlr4-runtime/4.5/antlr4-runtime-4.5.jar'.
            > peer not authenticated

* Try:
Run with --stacktrace option to get the stack trace. Run with --info or --debug option to get more log output.
````