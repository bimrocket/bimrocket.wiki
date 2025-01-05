# Installation (tomcat 10.1)

1. Install JDK17.
2. Install Apache Tomcat 10.1.x ([https://tomcat.apache.org/download-10.cgi](https://tomcat.apache.org/download-10.cgi)).
3. Install OrientDB (tested with version 3.1.11) ([https://orientdb.org/docs/3.1.x/fiveminute/java.html](https://orientdb.org/docs/3.1.x/fiveminute/java.html)).
4. Copy bimrocket.war inside `<TOMCAT_HOME>/webapps` folder.
5. Copy bimrocket-server.war inside `<TOMCAT_HOME>/webapps` folder.
6. Edit `<TOMCAT_HOME>/conf/catalina.properties` and add this line to set the location of your configuration file:
```
smallrye.config.locations=<my_config_location>
```
7. Start the tomcat server (`<TOMCAT_HOME>/bin/startup`) 
8. Once started, a yaml file will be created in `<my_config_location>`. Edit this file to change the parameters you need and restart the tomcat server for the parameters to take effect.