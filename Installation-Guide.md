Requirements:  
* Oracle Java 8 or higher  
* Apache Maven  
* Oracle JDBC Driver (ojdbc8) 
* Oracle Database 12c or higher  
* Apache Tomcat 7 or higher
* Node.js 
* Angular 4 or higher
* HSQLDB

### 1. Install JDBC
Due to Oracle's policies, the JDBC drivers are not directly included in the global Maven repository. The JDBC drivers must be downloaded from Oracle's website and installed in the local maven repository manually for each developer and deployment location. This can be done with the following command, filling in the <> with the appropriate information:  
        `mvn install:install-file -Dfile=<path-to-jdbc-jar> -DgroupId=com.oracle.jdbc -DartifactId=<driver name> -Dversion=<driver-version> -Dpackaging=jar `

The current version of the jdbc is listed in your maven POM file.

### 2. Configure Connection Pool
Running the project requires an Apache Tomcat server to host the files and Apache Maven to build the project dependencies. As noted earlier, the JDBC drivers must be installed in the local Maven repository. In addition there is a configurable properties file for establishing a Tomcat-JDBC Datasource and Connection Pool. Please note: the EC2 can only handle up to 50 connections at any one time, so adjust the connection pooling parameters accordingly.

### 3. Install Angular
The front-end of the application is served using an Angular server defaulted to localhost 4200. This configuration then sends requests to the back-end Java side via REST using port 8085. To run the front end in developer mode you need node_modules on your local machine. Simply download Node.js and enter the following: 
<br>`npm install -g @angular/core `
<br>` ng new <project name> `
<br>` cd <project name> `
<br>` npm install `

For Mac and Linux users: you may need higher permissions to run this operation. try adding the `sudo` command before installing.

Now that your project is built simply run `ng serve` or `npm start` to begin serving the Angular application on 4200.

### Configure Hibernate
Hibernate requires the configuration file, "hibernate.cfg.xml" to open the database connection and map the entities to database tables. This file has now been included in your maven project resources folder. The application is ready to be run after all dependencies are gathered. Simply set your environment variables for TRACKFORCE_DB_URL, TRACKFORCE_DB_USERNAME, and HBM_PW_ENV for your databases' url, username, and password respectively. These variable names are configurable using tomcat-jdbc.properties file. The contents of the database can be found in DBLoaderUtil.java, and can be run separately using the class' own main method.

### 5. Install and Configure HSQLDB
For testing, the application uses an in-memory database rather than the Trackforce RDS for a number of reasons. Trackforce tests against HSQLDB for this. To use HSQLDB, download the database from sourceforge and unzip the archive to wherever you choose. Then configure a properties file in the hsqldb directory of the folder structure. A sample implementation is as follows:
<br> `server.database.0 = file:hsqldb/testdb`
<br> `server.dbname.0 = testdb`

These configurations correspond to the following environment variables for HSQLDB:
<br>`TRACKFORCE_TEST_DB_URL = "jdbc:hsqldb:hsql://localhost/testdb"`
<br> `TRACKFORCE_TEST_DB_USER = "SA"`
<br> `TRACKFORCE_TEST_DB_PASS = " "`

These variable names can be modified using mock-tomcat-jdbc.properties. SA and no password are the default configuration parameters for HSQLDB.

After that, run the runServer.bat file and runManager.bat or runManagerSwing.bat to see your database. Alternately, you can use the following java commands for Mac:
<br>`java -classpath lib/hsqldb.jar org.hsqldb.server.Server --databas0 file:hsqldb/testdb --dbname.0 testdb`
<br>`java -classpath lib/hsqldb.jar org.hsqldb.util.DatabaseManager --databas0 file:hsqldb/testdb --dbname.0 testdb`
<br>`java -classpath lib/hsqldb.jar org.hsqldb.util.DatabaseManagerSwing --databas0 file:hsqldb/testdb --dbname.0 testdb`

From here you can begin using your hsqldb to get familiar with it or you can run the application's test runner.
Once you run the TestNG test runner, you should connect to your hsqldb and execute tests successfully. The script will throw a SchemaManagementException. This is expected behavior due to import.sql. To ensure the application runs in Trackforce's ADMIN schema, the following lines are executed:
<br>`SET DATABASE SQL SYNTAX ORA TRUE`
<br>`ALTER SCHEMA PUBLIC RENAME TO ADMIN`

This will set hsqldb to Oracle compatibility mode and rename the default PUBLIC schema to ADMIN before hibernate executes. The contents of the DB after execution can be found in TestLoaderDB.java. Alternatively, the import.sql only needs to run once. If it is more desirable to hide the logged exception, simply comment out the alter schema command

### Additional resources:
sonarlint (eclipse plugin for static code analysis)<br>
eclemma (code coverage plugin for eclipse)<br>
pmd (static code analyzer plugin, monitors a variety of principles including Law of Demeter and Cyclomatic Complexity)