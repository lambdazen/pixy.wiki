### Maven

If you are using Maven, you can add the following dependency to your project:

```
<dependency>
  <groupId>com.lambdazen.pixy</groupId>
  <artifactId>pixy</artifactId>
  <version>1.0-SNAPSHOT</version>
</dependency>
```

The project artifacts are hosted in the Sonatype OSS Maven Repository at https://oss.sonatype.org/content/groups/public/. You can configure this repository by following [these instructions](http://maven.apache.org/guides/mini/guide-multiple-repositories.html).

### Grape

You can use the following steps to load Pixy using Grape: 

```groovy
Grape.addResolver([name: 'sonatype-snapshots', root: 'https://oss.sonatype.org/content/repositories/snapshots', m2Compatible: 'true'])
Grape.grab([group:'com.lambdazen.pixy',module:'pixy',version:'1.0-SNAPSHOT'])
```

### Binary downloads

- [Pixy and dependent jars](https://docs.google.com/uc?authuser=0&id=0B8937eiiP2zwOWd1cjc2ZUJNV0U&export=download), excluding the Tinkerpop stack
- [Pixy, Bitsy and dependent jars](https://docs.google.com/uc?authuser=0&id=0B8937eiiP2zwUXlrOEx3S2ZERFU&export=download) for Gremlin environment (for use in the [Pixy tutorial](https://github.com/lambdazen/pixy/wiki/Pixy-Tutorial))
