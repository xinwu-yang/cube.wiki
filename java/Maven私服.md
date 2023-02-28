> pom.xml 配置私服

```xml
<!-- 公司私服-->
<repositories>
	<repository>
		<id>tievd</id>
		<url>http://125.71.201.14:8999/repository/maven-public/</url>
	</repository>
</repositories>

<!-- 阿里云加速maven插件拉取 -->
<pluginRepositories>
	<pluginRepository>
		<id>Aliyun-repos-public</id>
		<name>aliyun public</name>
		<url>https://maven.aliyun.com/repository/public/</url>
	</pluginRepository>
</pluginRepositories>
```