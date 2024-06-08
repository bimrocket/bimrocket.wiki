# Installation

1. Install JDK11 or JDK17.
2. Install Apache Tomcat 10.1.x ([https://tomcat.apache.org/download-10.cgi](https://tomcat.apache.org/download-10.cgi)).
3. Install OrientDB (tested with version 3.1.11) ([https://orientdb.org/docs/3.1.x/fiveminute/java.html](https://orientdb.org/docs/3.1.x/fiveminute/java.html)).
4. Copy bimrocket.war inside `<TOMCAT_HOME>/webapps` folder.
5. Copy bimrocket-server.war inside `<TOMCAT_HOME>/webapps` folder.
6. Set custom bimrocket-server configuration parameters in `<TOMCAT_HOME>/conf/Catalina/localhost/bimrocket-server.xml` file.
  The supported parameters for each service are described in [configuration parameters](https://github.com/bimrocket/bimrocket/wiki/bimrocket-server-configuration)