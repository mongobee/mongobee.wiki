## 1. Adding maven dependency <a name="secmaven"></a>
1.1. Maven
```xml
<dependency>
  <groupId>com.github.mongobee</groupId>
  <artifactId>mongobee</artifactId>
  <version>0.7</version>
</dependency>
```
1.2. Gradle
```javascript
compile 'org.javassist:javassist:3.18.2-GA' // workaround for ${javassist.version} placeholder issue*
compile 'com.github.mongobee:mongobee:0.7'
```

Latest version: [![Maven Central](https://maven-badges.herokuapp.com/maven-central/com.github.mongobee/mongobee/badge.svg)](https://maven-badges.herokuapp.com/maven-central/com.github.mongobee/mongobee)


<sub>*<a href="http://stackoverflow.com/questions/24712717/gradle-build-failing-with-coud-not-resolve-javassist-version-illegal-c" target="_blank">Gradle issue</a></sub>

## 2. Usage with Spring <a name="secspring"></a>

You need to instantiate _Mongobee_ object and configure it with your MongoDB credentials. If you use Spring you should instantiate it as a singleton bean in the context. In this case the migration process will be executed automatically with your context startup.

**mongobee** can be run manually as well (see below)

#### 2.1. Defining bean in java code

```java
@Bean
public Mongobee mongobee(){
  Mongobee runner = new Mongobee("mongodb://YOUR_DB_HOST:27017/DB_NAME");
  runner.setDbName("yourDbName");  // host must be set if not set in URI
  runner.setChangelogsBasePackage(
       "com.example.yourapp.changelogs"); // package to scan for changesets
  runner.setEnabled(true);         // optional: default is true
  
  return runner;
}
```
#### 2.2. Defining bean in XML  <a name="secxml"></a>

```java
<bean id="mongobee" class="com.github.mongobee.Mongobee">
    <constructor-arg value="mongodb://YOUR_DB_HOST:27017/DB_NAME"/> 
    <property name="dbName" value="yourDbName"/>
    <property name="enabled" value="true"/>
    <property name="changelogsBasePackage" 
              value="com.example.yourapp.changelogs"/>
</bean>
```
#### 2.3. Enabling @Profile annotation (option) <a name="secprofileen"></a>

To enable the @Profile integration (see section 6.), please inject _org.springframework.core.env.Environment_ to you runner.

Example:
```java
@Bean @Autowired
public Mongobee mongobee(Environment environment) {
    Mongobee runner = new Mongobee(uri);
    runner.setSpringEnvironment(environment)
    //... etc
}
```
## 3. Manual usage  <a name="secmanual"></a>

You can use **mongobee** without spring context. Then you need to execute migration manually by execute() method

```java
  Mongobee runner = new Mongobee("mongodb://YOUR_DB_HOST:27017/DB_NAME");
  runner.setDbName("yourDbName");  // host must be set if not set in URI
  runner.setChangelogsBasePackage(
       "com.example.yourapp.changelogs"); // package to scan for changesets
  runner.setEnabled(true);         // optional: default is true
  runner.execute();  // start migration methods
```

## 4. Mongo URI format <a name="securi"></a>
```javascript
mongodb://[username:password@]host1[:port1][,host2[:port2],...[,hostN[:portN]]][/[database[.collection]][?options]]
```

More details: [MongoClientURI docs](http://api.mongodb.org/java/2.12/com/mongodb/MongoClientURI.html)


## 5. Creating changelog  <a name="secchangelog"></a>

Changelog is a class that contains separate changesets.

```java
package com.example.yourapp.changelogs;

@Changelog
public class DatabaseChangelog {
  
  @Changeset(order = "001", id = "someChangeId", author = "testAuthor")
  public void initLoad(DB db){
     //...
  }

  // ...

}
```
#### 5.1. @Changelog

Class with changesets needs to be annotated by **@Changelog**. There can be more than one changelog class but **order** argument should be provided:

```java
@Changelog(order = "001")
public class DatabaseChangelog {
  //...
}
```
Changelogs are sorted by value of **order** argument and changesets are applied due to this order.

#### 5.2. @Changeset

Method annotated by **@Changeset** is taken and applied to the database. History of changesets applied are stored in _dbchangelog_ collection in your MongoDB

**Parameters**

_order_ - String for sorting changesets in one changelog. Sorting in alphabetical order, ascending. It can be a number, date etc.

_id_ - name of a changeset, **unique** for all changelogs in a Database

_author_ - changeset's author name

_runAlways_ - [optional, default: false] changeset will always be executed but only first execution event will be stored in _dbchangelog_ collection

* 5.2.1 . Changeset method

Method annotated by @Changeset can have one of the following definition:
```java
@Changeset(order = "001", id = "someChangeWithoutArgs", author = "testAuthor")
public void someChange() {
   // method without arguments can do some non-db changes
}

@Changeset(order = "002", id = "someChangeWithDb", author = "testAuthor")
public void someChange(DB db) {
  // com.mongodb.DB : original MongoDB driver, operations allowed by driver are possible
  // example: 
  DBCollection mycollection = db.getCollection("mycollection ");
  BasicDBObject doc = new BasicDBObject().append("test", "1");
  mycollection .insert(doc);
}

@Changeset(order = "003", id = "someChangeWithJongo", author = "testAuthor")
public void someChange(Jongo jongo) {
  // org.jongo.Jongo : Jongo driver can be used, used for simpler notation
  // example:
  MongoCollection mycollection = jongo.getCollection("mycollection");
  mycollection.insert("{test : 1}");
}
```

## 6. Using @Profile annotation <a name="secprofile"></a>

**mongobee** accepts Spring's _org.springframework.context.annotation.Profile_ annotation. If a Changelog or Changeset is @Profile-annotated, then it is activated according to in the app's active profile.

Changeset example:
 - the changeset will be invoke in dev profile
```java
@Profile("dev")
@Changeset(author = "testuser", id = "myDevChangest", order = "01")
public void devEnvOnly(DB db){
  // ...
}
```
Changelog example:
 - all changesets will be invoke in "test" profile
```java
@Changelog(order = "1")
@Profile("test")
public class ChangelogForTestEnv{
  @Changeset(author = "testuser", id = "myTestChangest", order = "01")
  public void testingEnvOnly(DB db){
    // ...
  } 
}
```
**Requirement** 
To enable the Profile integration, please inject _org.springframework.core.env.Environment_ to Mongobee runner from your Spring application:
```java
  // in your Bean:
@Autowired
Environment environment;

  // in the Mongobee runner:
runner.setSpringEnvironment(environment);
```
or in Bean definition
```java
@Bean @Autowired
public Mongobee mongobee(Environment environment) {
    Mongobee runner = new Mongobee(uri);
    runner.setSpringEnvironment(environment)
    //... etc
}
```