## Prerequisites

This documentation assumes you have an environment with the following infrastructure:

1. You have tomcat installed and you know where the webapps directory is (e.g. /var/lib/tomcat6/webapps on Ubuntu).
2. You have a mysql database setup, know the database's name and have a database user (that can create tables in the database).
3. You have created a directory somewhere for jackrabbit (e.g. /opt/jackrabbit) 

## Get jackrabbit

In order to run jackrabbit as a web application in tomcat you need to get

* the jackrabbit war file, jackrabbit-webapp-2.4.X.war (http://www.apache.org/dyn/closer.cgi/jackrabbit/2.4.3/jackrabbit-webapp-2.4.3.war)
* jcr-2.0.jar (http://download.oracle.com/otndocs/jcp/content_repository-2.0-fr-oth-JSpec/)
* mysql-connector-java.jar (http://dev.mysql.com/downloads/connector/j/)

## Setup

Jackrabbit needs to be configured for tomcat and mysql. There are three files that need to be created or modified.

### repository.xml

To get jackrabbit running with mysql you need to customize the standard repository.xml. You need to setup a PersistencyManager to use mysql:

Look for all elements with PersistencyManager:

```
<PersistenceManager class="org.apache.jackrabbit.core.persistence.pool.DerbyPersistenceManager">
    <param name="url" value="jdbc:derby:${wsp.home}/db;create=true"/>
    <param name="schemaObjectPrefix" value="${wsp.name}_"/>
</PersistenceManager>
```

and replace the definition with

```
<PersistenceManager class="org.apache.jackrabbit.core.persistence.pool.MySqlPersistenceManager">
    <param name="url" value="jdbc:mysql://127.0.0.1:3306/jackrabbit"/> <!-- use your database setup -->
    <param name="user" value="jackrabbit" />                           <!-- use your database user -->
    <param name="password" value="jackrabbit" />                       <!-- use your database user's password -->
    <param name="schema" value="mysql"/>
    <param name="schemaObjectPrefix" value="pm_ws_${wsp.name}_"/>
</PersistenceManager>
```

and 

```
<PersistenceManager class="org.apache.jackrabbit.core.persistence.pool.DerbyPersistenceManager">
    <param name="url" value="jdbc:derby:${rep.home}/version/db;create=true"/>
    <param name="schemaObjectPrefix" value="version_"/>
</PersistenceManager>
```

with

```
<PersistenceManager class="org.apache.jackrabbit.core.persistence.pool.MySqlPersistenceManager">
    <param name="url" value="jdbc:mysql://127.0.0.1:3306/jackrabbit"/> <!-- use your database setup -->
    <param name="user" value="jackrabbit" />                           <!-- use your database user -->
    <param name="password" value="jackrabbit" />                       <!-- use your database user's password -->
    <param name="schema" value="mysql"/>
    <param name="schemaObjectPrefix" value="pm_vs_"/>
</PersistenceManager>
```

You can find an already moodified file here: <https://github.com/jackalope/jackalope/wiki/files/repository.xml>

### boostrap.properties

In order to tell the web application where the repository is located we need to tell it in the file 'bootstrap.properties'. 

The most important line is

```
# point this to your custom repository.xml
repository.config=/opt/jackrabbit/repository.xml
```

Here is a complete version of the file <https://github.com/jackalope/jackalope/wiki/files/bootstrap.properties>

### web.xml

The last thing we need to do is tell the web application where bootstrap.properties is. This is done in the web.xml file:

Look for `bootstrap-config` in the web.xml and point it to your bootstrap.properties:

```
<init-param>
    <param-name>bootstrap-config</param-name>
    <param-value>/opt/jackrabbit/bootstrap.properties</param-value>  <!-- replace with your location -->
    <description>
        Property file that hold the same initialization properties than
        the init-params below. If a parameter is specified in both
        places the one in the bootstrap-config wins.
    </description>
</init-param>
```

Find a usable file here: <https://github.com/jackalope/jackalope/wiki/files/web.xml>  

## Putting it all together

1. Place repository.xml and bootstrap.properties in the file you created before (Prerequisites, step 3). 
2. Place the jackrabbit war file in tomcat's webapps directory (optionally renaming it to jackrabbit.war as the war's filename will be part of the url of the web application). 
3. Put jcr-2.0.jar and mysql-connector-java.jar in tomcat's lib directory (/usr/share/tomcat6/lib on Ubuntu).
4. Start or restart tomcat (`sudo service tomcat6 restart` on Ubuntu). Once tomcat is running it will unpack the war file and put its content to the jackrabbit directory below webapps. 
5. Stop tomcat (`sudo service tomcat6 stop` on Ubuntu) and put your web.xml file in webapps/jackrabbit/WEB-INF replacing the existing (or edit the existing file as described above).
6. Start tomcat. Jackrabbit can now be reached at http://localhost:8080/jackrabbit (or whatever port your tomcat is running on).