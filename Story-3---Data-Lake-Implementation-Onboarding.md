## Story 3 - Data Lake Implementation - Onboard Incoming Media into Structured Model
### Description
This task is about publishing ingested media into
a unified data model which will tag each media for future search or classification.

### Instruction
#### Video Processing basic
![Video Processing Basic](img/VideoProcessingBasic.png)
##### 1. Color Space
RGB color space is pretty straightforward. There is another called YUV color space. This encoding takes human perception into account, defined as luma(Y) and two chrominance(UV). The transformation between RGB and YUV(YCbCr) could be:
```
Y = wr*R + wg*G + wb*B
Cb = wCb*(B - Y)
Cr = wCr*(R - Y)
```
##### 2. Video Compression Standard
We will use H.264 for this project since it is the most popular video streaming standard. The composition of H.264 compression is:
![H.264.png](img/H.264.png)
A image can be divided into different `slices` and `NAL(Network Abstraction Layer)` is a unit that can contain payload or meta data.

`Reference Frames` can be used to compress block with the same frame. `Motion Vectors` can be used for `Block Matching` that can use the stored residual and vector to construct current block.

##### 3. Digital Multimedia Container Format
###### MPEG-4 (MP4) Format
The file specification of MP4 looks like this:
![MP4Format](img/MP4Format.jpg)
`MoovBox` block stores all meta data for decoding. So the larger the video is, the larger this block is. That is why streaming MP4 file is slow since player needs to download complete `MoovBox` at first.

###### m3u8 Format
m3u8 (m3u format with UTF-8) file is the indexing file for HTTP Live Streaming. A simple m3u8 indexing file looks like this:

![m3u8Format](img/m3u8Format.jpg)

Some common keywords look like this:
```
#EXTM3U                     m3u header, at the first line
#EXT-X-MEDIA-SEQUENCE       The index of the first TS file
#EXT-X-TARGETDURATION       The longest time of TS files
#EXT-X-ALLOW-CACHE          Cache allowed
#EXT-X-ENDLIST              End of m3u file
#EXTINF                     Extra info about the TS files
```

###### MPEG-Transport Stream(TS) Format
The basic element of TS format is TS packet. One TS packet could be PAT packet, PMT packet, multiple Audio packets, multiple Video packets and other info packets.

The overview of TS stream decoding is:
```
1. Find PAT packet with PID 0x0
2. Use program_map_PID to find PID of PMT packets
3. PMT packet contain Video/Audio packets' PID their codec(determine decoder) and PCR packets' PID.
4. Video/Audio packets are organized by PES format and one frame is one PES packet. Since one TS packet is only 184 Bytes but one frame is definitely larger than that, one PES packet is distributed in multiple TS packets.
```

##### 4. Video Stream Protocol
###### HTTP Live streaming
The media files will be segmented into different TS files and using m3u8 file as index. Client will request m3u8 file at first, then use this file to get access to TS stream. Supported compression standards are H.264 and ACC. The structure of HLS looks like this:

![HLS](img/HLS.png)

The benefit of this protocol is it supports almost all kinds of platform. Also we can adjust bit rate when streaming.

The disadvantage is the latency is higher than the others.

HDS, DASH protocol is pretty similar but developed by different companies.

###### Real Time Messaging protocol
RTMP is based on TCP protocol. So you need Flash player to support. The latency is minimum but it is on Presentation layer and also Flash is deprecated.

#### Technology Selection



#### Gradle Script change
##### Gradle build.script for multiple projects
For multiple projects, we can create a single `build.gradle` in root folder and put all configurations into it, or create multiple `build.gradle` and put them into their own subprojects. For this project, we choose the latter. So we put our `Hello World` project into a subfolder called `Hello-World` and create our first module called `Lake-Onboarding`. We only keep the `repositories` setting in the root `build.gradle`:
```Gradle
allprojects {
  repositories {
    jcenter()
    mavenCentral()
  }
}

subprojects {
}
```

For the original `Hello-World` project, its build script looks like this:
The only difference is the version of spring boot is upgraded to 2.0.4. The reason will be explained later.

```Gradle
plugins {
    id 'java'
    id 'idea'
    id 'eclipse'
    id 'org.springframework.boot' version '2.0.4.RELEASE'
    id 'io.spring.dependency-management' version '1.0.6.RELEASE'
}

jar {
    baseName = 'hello-world'
    version = project.properties['version']
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-jersey'
    implementation 'org.springframework.boot:spring-boot-starter-webflux'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'org.glassfish.jersey.test-framework:jersey-test-framework-core:2.27'
    testImplementation 'org.glassfish.jersey.test-framework.providers:jersey-test-framework-provider-inmemory:2.27'
}

test {
    exclude 'helloWorld/HelloWorldAppIntegrationTests.class'
}
```

For the new `Lake-Onboarding` project, its build script look like this:

```Gradle
buildscript {
    repositories {
        jcenter()
        mavenCentral()
    }

    dependencies {
        classpath 'mysql:mysql-connector-java:5.1.39'
    }
}

plugins {
    id 'java'
    id 'idea'
    id 'eclipse'
    id 'org.springframework.boot' version '2.0.4.RELEASE'
    id 'io.spring.dependency-management' version '1.0.6.RELEASE'
}

jar {
    baseName = 'lake-onboarding'
    version = project.properties['version']
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-jersey'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'mysql:mysql-connector-java:5.1.39'
    implementation 'org.apache.commons:commons-lang3:3.8'
    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'org.glassfish.jersey.test-framework:jersey-test-framework-core:2.27'
    testImplementation 'org.glassfish.jersey.test-framework.providers:jersey-test-framework-provider-inmemory:2.27'
}


task dbRemove {
    def mysql = buildscript.configurations.classpath.find { it.toString().contains("mysql-connector-java") }
    URLClassLoader loader = GroovyObject.class.classLoader
    loader.addURL(file(mysql).toURL())

    gradle.ext.sql = groovy.sql.Sql.newInstance(project.properties['dbUrl']
            , project.properties['dbUserId']
            , project.properties['dbPassword']
            , project.properties['dbDriver'])

    gradle.ext.sql.execute(new File(project.rootDir.toString() + '/Lake-Onboarding/db/scripts/remove_tables.sql').text)
}

task dbCreate {
    mustRunAfter(dbRemove)
    gradle.ext.sql.execute(new File(project.rootDir.toString() + '/Lake-Onboarding/db/scripts/create_database.sql').text)
}


task dbRecreate {
    dependsOn 'dbRemove', 'dbCreate'
}

task datastoreRecreate {
    dependsOn 'dbRecreate'
}
```

Since we will use Hibernate framework for this module, we add `spring boot jpa starter` dependency which will introduce  `Hibernate` for ORM and embedded `HikariCP` for database connection pool.

Another difference is than we use `Gradle` custom tasks for RDBMS database creation. The details will be explained in the next section.

__** Note : `Important : Webflux slash Jersey issue`__

You should take care of the version of spring boot. When using `starter jersey` and other starter dependencies such as webflux or data-jpa, some starter dependencies will bring other auto configured web framework and are in conflict with Jersey.

Accourding to [this link](https://stackoverflow.com/questions/50912879/handler-method-in-spring-boot-with-jersey-not-found-in-test), this bug was fixed the version 2.0.4. So choose spring boot higher than 2.0.4.

##### Gradle for MySQL database initialization
In this project, we use `Gradle` to manage corresponding RDBMS initialization. As we mentioned in Story 2, for Gradle its own dependency, we need to configure in `buildscript` block. In this block, declaring dependency use keyword `classpath` instead of `implementation/compile`.  

In order to connect to RDBMS, we need to use `mysql:mysql-connector-java` module. However, even we declare this, we still need to manually let the groovy class loader load this module by these three lines:
```Gradle
def mysql = buildscript.configurations.classpath.find { it.toString().contains("mysql-connector-java") }
URLClassLoader loader = GroovyObject.class.classLoader
loader.addURL(file(mysql).toURL())
```

Another blocker is the custom extension of DefaultTask is not working for building JDBC connection. So, we use groovy global variable to reuse JDBC connection. The syntax for this varialbe in Gralde is `gradle.ext.[variable name]`.

__** Note : `JDBC connector timezone issue`__

According to [this link](https://stackoverflow.com/questions/26515700/mysql-jdbc-driver-5-1-33-time-zone-issue), when we use connector version 5.1.33, we need to specify the `serverTimezone` explicitly. So we choose version 5.1.39 here.

__** Note : Java Package Structure Package by Feature vs Layer__

We choose package by feature in this project. The benefit of this is each package is a independent feature and all modifications related to a feature will be in one package. We can see a example of two different package structure.

This is package by layers:
```
├── controller
│   ├── LoginController.java
│   ├── NewsController.java
│   └── RegisterController.java
├── customView
│   ├── CustomEditText.java
│   ├── CustomTextView.java
│   └── FloatingTextView.java
├── db
│   └── DBHelper.java
├── model
│   ├── News.java
│   └── User.java
├── network
│   └── NetworkHelper.java
├── utils
│   └── BitmapUtil.java
└── view
    ├── LoginView.java
    ├── NewsView.java
    └── RegisterView.java
```
As we can see, the project is divided into MVC model(layers). It is clear at first but the codes in each package will grow when more and more features were introduced. Also modified one feature need go through almost all packages. This make entire project unmanageable.

This is package by features:
```
├── customView
│   ├── CustomEditText.java
│   └── CustomTextView.java
├── db
│   └── DBHelper.java
├── features
│   ├── login
│   │   ├── LoginController.java
│   │   └── LoginView.java
│   ├── news
│   │   ├── FloatingTextView.java
│   │   ├── NewsController.java
│   │   └── NewsView.java
│   └── register
│       ├── RegisterController.java
│       └── RegisterView.java
├── model
│   ├── News.java
│   └── User.java
├── network
│   └── NetworkHelper.java
└── utils
    └── BitmapUtil.java
```
As we can see, with this approach, modification of one feature will be limited in the same package. One team for one feature is equivalent to one team for one package.

#### Hibernate Framework/ORM 101
##### Hibernate Framework Configuration Trick
Hibernate can be configured via XML or annotation(Java Persistence Api). We use annotation configuration in this project.

At first, we need to specify the RDBMS connection with the help of `Spring Boot`. We only need to put these into `application.properties`:
```
spring.datasource.url = jdbc:mysql://localhost:3306/uvds
spring.datasource.username = root
spring.datasource.password=

spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQL5Dialect
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```
For the property `spring.datasource.url = jdbc:mysql://localhost:3306/uvds`, the port 3306 is MySQL default setting and `uvds` is the preset database name.

For this property `spring.jpa.hibernate.ddl-auto`, at most of time, you should specify this as `update`. Since `update` will create new tables and maintain old data.

For this property `spring.jpa.properties.hibernate.dialect`, it seems to me only `MySQL5Dialect` works(? compared with `MySQLDialect`).


##### Hibernate Date Format Mapping in Entity
Since in Java, `java.sql.Timestamp` is the subclass of `Date`, when we define `@Entity` for Hibernate, the insert POJO may be different from return POJO from Hibernate(insert `Date` class but return `Timestamp` class). So, I suggest use `Timestamp` to define date type instead of `Date`.

##### Hibernate sessionFactory vs EntityManager
`sessionFactory` is Hibernate its own api and `EntityManager` is JPA's api.

##### Hibernate/JPA Transient vs Persistent vs Detached
Session(Persistence context) is just a synchronizer object that tracks the state of a limited set of Java objects and makes sure that changes on those objects are eventually persisted back into the database.

`Transient`: newly initialized object, not in session, not persisted

`Persistent`: persisted, will be in session

`Detached`: persisted, but not in session

We can see how JPA changes object state in the following chart:

![JPAState](img/JPAState.png)

In the chart above, `Managed` is same as `Persistent` we mentioned.

__**Note : pesist() will set id for you__

You should not set primary key field, you have to do it in raw sql
primary key in ORM start at 1(guess differ from Java default 0)

__**Note : merge()__

`EntityManager.merge()` will insert a new one when id in the object is not valid and merge with existing record when id is valid. Also, the id field will not be set as what `pesist()` does

##### Spring Transaction Management for JPA
As we know, managing JPA transaction is verbose. We need to add many codes unrelated to business logic for transaction management like the following:
```Java
UserTransaction utx = entityManager.getTransaction();
try {
    utx.begin();
    businessLogic();
    utx.commit();
} catch(Exception ex) {
    utx.rollback();
    throw ex;
}
```
We need to manage transaction manually and add rollback when exception happens.

To solve this, Spring JPA Framework(which is embedded in Spring Boot) can help us manage transaction with annotation. Spring JPA provides AOP pattern to make it clean.

There are some common Spring JPA Annotations like these:

`@Repository`: Enable exception translation from JPA exceptions to Spring’s DataAccessException hierarchy

`@Transactional`: Make sure the `save/persist/merge(...)` operation is `running in a transaction`. By default, method annotated with it will auto commit and auto rollback. To free the clients from the decision whether to call `merge(…)` or `persist(…)` on the EntityManager, Spring JPA uses the id-field to decide whether we consider an object as new or not(That is why when primary key is set before `persist`, a exception will be throw). Also, `@Transactional` only roll back for `RuntimeException` by default, you need to specify `@Transactional(rollbackFor = Exception.class)` in order to roll back fro `Exception`.

Also, Spring JPA has set up a `CRUD` template class for you called `JpaRepository` which contains basic `CRUD` operations.

__** Note : Further Info**__

`@Transactional` annotation can specify `isolation level` and `propagation level`.

##### How Spring Boot, HikariCP and Hibernate work together
The connection pool like HikariCP will implement its own `DataSource` and this interface is another way of setting up connection with RDBMS(compared with `DriverManager`). Spring Boot will configure implementation of `DataSource` for you and Hibernate will use this interface.

##### TODO JPA Foreign Key and Cascade type
##### TODO The sequence of oneToMany persist

##### Spring Boot Unit Test with In Memory Database H2 and Hibernate
For the unit test, in order to avoid database contamination, it is better to use in memory database instead of database for production since in memory database will clean all the data when application exit. So, for the unit test against DAO, we chose H2.

There are a lot tutorial online about checking H2 database through web console. But it needs more configuration for Junit test. Since H2 console need corresponding container server start, but junit does not do that. That is why we can not get access to console.

Also we can see those properties like the url: `jdbc:h2:mem:testdb`, user: `sa` and blank password in those tutorial. They actually come from debug info of default setting of spring boot hibernate.







### Reference
[RGB, YUV](https://blog.csdn.net/leixiaohua1020/article/details/50534150)

[Video Encoding](https://blog.csdn.net/leixiaohua1020/article/details/18893769)

[Digital Processing In All](http://www.samirchen.com/video-concept/)

[Virtual HLS with MP4, m3u8](https://www.cnblogs.com/haibindev/p/8427503.html)

[HLS VS DASH VS HDS VS RTMP](https://www.jianshu.com/p/8b803ba0e526)

[MTEG-2 TS](https://blog.csdn.net/NB_vol_1/article/details/57416971)

[Gradle Multi Project](https://rominirani.com/gradle-tutorial-part-3-multiple-java-projects-5b1c4d1fbd8d)

[JPA Foreign](https://www.jianshu.com/p/3258bc2b2d26)

[Package Structure](http://hackeris.me/2016/02/22/package_by_feature/)

[Spring Boot + Jersey + JPA + Hibernate](https://www.concretepage.com/spring-boot/spring-boot-jersey-rest-jpa-hibernate-crud-example#properties)

[Spring JPA Guide](https://spring.io/blog/2011/02/10/getting-started-with-spring-data-jpa/)

[Spring JPA @Transactional](https://dzone.com/articles/how-does-spring-transactional)

[JPA State](https://vladmihalcea.com/a-beginners-guide-to-jpa-hibernate-entity-state-transitions/)
