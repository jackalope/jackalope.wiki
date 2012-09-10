## Prerequistes

This documentation assumes you have an environment with the following infrastructure:

1. You have tomcat installed and you know where the webapps directory is (e.g. /var/lib/tomcat6/webapps on Ubuntu).
2. You have a mysql database setup, know the database's name and have a database user (that can create tables in the database).
3. You have created a directory somewhere for jackrabbit (e.g. /opt/jackrabbit) 

## Get jackrabbit

In order to run jackrabbit as a web application in tomcat you need to get the jackrabbit war file (jackrabbit-webapp-2.4.X.war, http://www.apache.org/dyn/closer.cgi/jackrabbit/2.4.3/jackrabbit-webapp-2.4.3.war), jcr-2.0.jar (http://download.oracle.com/otndocs/jcp/content_repository-2.0-fr-oth-JSpec/) and mysql-connector-java.jar (http://dev.mysql.com/downloads/connector/j/).

## Setup

Jackrabbit needs to be configured for tomcat and mysql. There are three files that need to be created or modified.

### repository.xml



### boostrap.properties

### web.xml  

