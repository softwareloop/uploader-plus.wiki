Since version 1.2, uploader-plus is available on the Maven Central repository so
you do not need to download it manually or compile it to use it.

If you're using Maven for your Alfresco customisation project and if you want to
include (overlay) uploader-plus in your build, you'll need to add the following
dependencies.

In your Alfresco repo project:

```xml
<dependency>
    <groupId>com.softwareloop</groupId>
    <artifactId>uploader-plus-repo</artifactId>
    <version>1.2</version>
</dependency>
```

In your Share project:

```xml
<dependency>
    <groupId>com.softwareloop</groupId>
    <artifactId>uploader-plus-surf</artifactId>
    <version>1.2</version>
</dependency>
```

For more information see the Maven Alfresco Plugin
[introduction](https://artifacts.alfresco.com/nexus/content/repositories/alfresco-docs/alfresco-sdk-aggregator/latest/plugins/alfresco-maven-plugin/index.html)
and [advanced usage](https://artifacts.alfresco.com/nexus/content/repositories/alfresco-docs/alfresco-sdk-aggregator/latest/plugins/alfresco-maven-plugin/advanced-usage.html).
