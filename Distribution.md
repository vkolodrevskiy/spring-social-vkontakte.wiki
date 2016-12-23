### Maven
Add to `pom.xml`

Repository:
```xml
<repositories>
        <!-- Fugru repository, contains spring-social-vkontakte -->
        <repository>
            <id>snapshot</id>
            <name>Fugru Maven Snapshot Repository</name>
            <url>http://fugru.com/archiva/repository/snapshots</url>
            <releases><enabled>false</enabled></releases>
            <snapshots><enabled>true</enabled></snapshots>
        </repository>
</repositories>
```
Dependency:
```xml
<dependencies>
        <dependency>
            <groupId>org.springframework.social</groupId>
            <artifactId>spring-social-vkontakte</artifactId>
            <version>2.0.0.BUILD-SNAPSHOT</version>
        </dependency>
</dependencies>
```
### Gradle
Add to `build.gradle`

Repository:
```groovy
repositories {
  maven { url 'http://fugru.com/archiva/repository/snapshots' }
}
```
Dependency:
```groovy
compile "org.springframework.social:spring-social-vkontakte:2.0.0.BUILD-SNAPSHOT"
```