## Adding maven dependency

```xml
<dependency>
  <groupId>com.github.mongobee</groupId>
  <artifactId>mongobee</artifactId>
  <version>0.4</version>
</dependency>
```

## Usage with Spring

You need to instantiate _Mongobee_ object and configure it with your MongoDB credentials. If you use Spring you should instantiate it as a singleton bean in the context. In this case the migration process will be executed automatically with your context startup.

**mongobee** can be run manually as well (see below)

### Defining bean in java code

```javascript
@Bean
public void mongobee(){
  Mongobee runner = new Mongobee("mongodb://YOUR_DB_HOST:27017/DB_NAME");
  runner.setDbName("yourDbName");  // host must be set if not set in URI
  runner.setChangelogsBasePackage(
       "com.example.yourapp.changelogs"); // package to scan for changesets
  runner.setEnabled(true);         // optional: default is true
}
```
### Mongo URI format
```javascript
mongodb://[username:password@]host1[:port1][,host2[:port2],...[,hostN[:portN]]][/[database[.collection]][?options]]
```
More details: [MongoClientURI docs](http://api.mongodb.org/java/2.12/com/mongodb/MongoClientURI.html)

### Defining bean in XML 

```xml
<bean id="mongobee" class="org.monjeez.Mongobee">
    <constructor-arg value="mongodb://YOUR_DB_HOST:27017/DB_NAME"/> 
    <property name="dbName" value="yourDbName"/>
    <property name="enabled" value="true"/>
    <property name="changelogsBasePackage" 
              value="com.example.yourapp.changelogs"/>
</bean>
```

## Execute process manually
```javascript
  Mongobee runner = new Mongobee("mongodb://YOUR_DB_HOST:27017/DB_NAME");
  runner.setDbName("yourDbName");  // host must be set if not set in URI
  runner.setChangelogsBasePackage(
       "com.example.yourapp.changelogs"); // package to scan for changesets
  runner.setEnabled(true);         // optional: default is true
  runner.execute();  // start migration methods
```

