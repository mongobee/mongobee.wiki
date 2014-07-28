## Usage with Spring

You need to instantiate Monjeez object and configure it with your MongoDB credentials. If you use Spring you should instantiate it as a singleton bean in the context. In this case the migration process will be executed automatically with your context startup.

Monjeez can be run manually as well (see below)

### Defining bean in java code

```javascript
@Bean
public void monjeez(){
  Monjeez runner = new Monjeez();
  runner.setDbName("yourDbName");  // host must be set
  runner.setHost("yourMongoHost"); // optional: default is localhost
  runner.setPort(27017);           // optional: default is 27017
  runner.setEnabled(true);         // optional: default is true
  runner.setChangelogsBasePackage(
       "com.example.yourapp.changelogs"); // package to scan for changesets
}
```
### Adding authorisation
```javascript
// ...
runner.setAuth(new MongoAuth("user", "pass"));
```
### Defining bean in XML 

```xml
<bean id="monjeez" class="org.monjeez.Mongeez">
    <property name="dbName" value="yourDbName"/>
    <property name="host" value="yourDbHost"/>
    <property name="executeEnabled" value="true"/>
    <property name="changelogsBasePackage" 
              value="com.example.yourapp.changelogs"/>
</bean>
```

## Execute process manually
```javascript
Monjeez runner = new Monjeez();
runner.setDbName("yourDbName");  // host must be set
runner.setHost("yourMongoHost"); // optional: default is localhost
runner.setPort(27017);           // optional: default is 27017
runner.setEnabled(true);         // optional: default is true
runner.setChangelogsBasePackage(
     "com.example.yourapp.changelogs"); // package to scan for changesets

runner.execute();  // start migration methods
```

