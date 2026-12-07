# Fancy-BOM

Centralized dependency version alignment.

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>fan</groupId>
            <artifactId>fancy-bom</artifactId>
            <version>4.2.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

# Fancy-Parent

Unified build conventions and plugin configuration.

```xml
<parent>
    <groupId>fan</groupId>
    <artifactId>fancy-parent</artifactId>
    <version>4.2.0</version>
    <relativePath/>
</parent>
```
