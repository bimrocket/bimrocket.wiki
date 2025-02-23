# Installation (tomcat 10.1)

1. Install JDK17.
2. Install Apache Tomcat 10.1.x ([https://tomcat.apache.org/download-10.cgi](https://tomcat.apache.org/download-10.cgi)).
3. Copy bimrocket.war inside `<TOMCAT_HOME>/webapps` folder.
4. Copy bimrocket-server.war inside `<TOMCAT_HOME>/webapps` folder.
5. Set `BIMROCKET_DATA_PATH` property that points to the directory that contains the data and the configuration file:
   - By default `BIMROCKET_DATA_PATH` points to `${user.home}/bimrocket`.
   - You can change the default `BIMROCKET_DATA_PATH` in different ways:
     - Edit `<TOMCAT_HOME>/conf/catalina.properties` and add this line: `BIMROCKET_DATA_PATH=<my_location>`
     - Create an environ variable: `BIMROCKET_DATA_PATH=<my_location>`

6. Start the tomcat server (`<TOMCAT_HOME>/bin/startup`) 
7. Once started, a yaml file will be created in `${BIMROCKET_DATA_PATH}/bimrocket-server.yaml`. Edit this file to change the parameters you need and restart the tomcat server for the parameters to take effect.

By default, OrientDB embedded databases are created automaticaly in `${BIMROCKET_DATA_PATH}/db`.
You can change the database urls in `bimrocket-server.yaml` file to create the databases in a remote OrientDB server.
