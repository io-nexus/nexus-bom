# nexus-bom

在 Maven 父 POM 的 `dependencyManagement` 中导入 `nexus.io:nexus-bom:1.0.0`，子模块就可以省略受管依赖的版本。BOM 只提供版本，不会把这些库全部加入应用。

## 只引入需要的模块

下面的应用选用 Web 框架和数据库扩展，不会因为导入 BOM 而启动 Redis 或 Nacos。

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>nexus.io</groupId>
      <artifactId>nexus-bom</artifactId>
      <version>1.0.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>
<dependencies>
  <dependency>
    <groupId>nexus.io</groupId>
    <artifactId>tio-boot</artifactId>
  </dependency>
  <dependency>
    <groupId>nexus.io</groupId>
    <artifactId>tio-boot-db</artifactId>
  </dependency>
</dependencies>
```

## 版本和本地构建

| 组件 | 版本 |
| --- | --- |
| `java-model` / `jfinal-aop` | 1.2.8 / 1.4.0 |
| `tio-boot` 及其 HTTP、WebSocket 和核心模块 | 2.1.9 |
| `java-db` / `api-table` / `java-openai` | 1.6.3 / 1.6.2 / 1.3.9 |
| `tio-cloud` 的四个子模块、[八个可选扩展](https://github.com/io-nexus/tio-boot-extensions)和[工程生成器](https://github.com/io-nexus/tio-boot-generator) | 1.0.0 |

完整清单见 [pom.xml](pom.xml#L14-L45)。JDBC 驱动、短信和存储厂商 SDK 等第三方依赖由应用按需提供。

这些坐标对应当前源码，不代表远程 Maven 仓库已有最新内容。本地联调时先在本仓库运行 `mvn install`，再按依赖顺序安装所需源码：`java-model` → `tio-boot` → `java-db` → 需要它们的库和扩展。用 `mvn dependency:tree -Dincludes=nexus.io` 检查应用解析到的版本。若同版本旧 JAR 缺少新 API，请重新安装对应源码并重新打包应用。
