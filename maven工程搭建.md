## 下载maven以及maven eclipse插件 ##
maven下载路径：

maven eclipse下载路径：

安装maven以及maven eclipse插件：

插件下载：http://maven.apache.org/archives/maven-1.x/plugins/eclipse/downloads.html

## 配置maven ##
### 配置环境变量 ###
MAVEN_HOME = D:\maven\maven\apache-maven-3.3.3

MAVEN = %MAVEN_HOME%\bin

### 配置settings.xml文件 ###
`<localRepository>D:\maven\repository</localRepository> `

`
   <mirror>
      <id>mirrorId</id>
      <mirrorOf>repositoryId</mirrorOf>
      <name>Human Readable Name for this Mirror.</name>
      <url>http://maven.oschina.net/</url>
    </mirror>
http://repository.sonatype.org/content/groups/public/
`
### 建立父子工程 ###

### maven插件开发 ###
参考文章：
http://blog.sina.com.cn/s/blog_3e3e61fb0100k08z.html

http://www.jianshu.com/p/a8f5830bbd98

http://somebody-hjh.iteye.com/blog/726086

插件的运行方式为： 
` mvn groupID:artifactID:version:goal  `

### 常见问题解决 ###
http://blog.csdn.net/xxd851116/article/details/25197373