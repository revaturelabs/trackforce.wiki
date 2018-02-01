Requirements:  
* Oracle Java 8 or higher  
* Apache Maven  
* Oracle JDBC Driver (ojdbc8) 
* Oracle Database 12c or higher  
* Apache Tomcat 7 or higher
* Node.js 
* Angular 4 or higher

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

For running headless browser tests locally install the launcher then run the tests
<br>`npm install --save-dev karma-phantomjs-launcher `
<br>` ng test --single-run --browsers PhantomJS `  

### Database Configuration
We use two separate databases, a remote Tomcat database on an RDS, and an in-memory HSQL database. To configure these we use a mixture of the standard `hibernate.cfg.xml` in conjunction with a properties files. Both the Tomcat and HSQL databases are configured with the `hibernate.cfg.xml`, which contains the shared configuration properties as well as the mappings from java beans to database tables. In order to specify the different configuration between the two databases, we use separate a properties file for each database. In `main/resources`, the file `tomcat-jdbc.properties` contains the properties for the tomcat database, while in `test/resources` folder, the file `hsql-jdbc.properties` details the properties for the HSQL in memory database.

The properties files use a number of environment variables which hide sensitive data. The `tomcat-jdbc.properties` file references the environment variables `TRACKFORCE_DB_URL`, `TRACKFORCE_DB_USERNAME`, and `HBM_PW_ENV` for the tomcat database url, username, and password respectively.

In `hsql-jdbc.properties` the following environment variables are referenced and should be set to the following values
<br>`TRACKFORCE_TEST_DB_URL = "jdbc:hsqldb:mem:mockdb"`
<br> `TRACKFORCE_TEST_DB_USER = "SA"`
<br> `TRACKFORCE_TEST_DB_PASS = " "`

These variable names can be modified using mock-tomcat-jdbc.properties. "SA" and no password are the default configuration parameters for HSQL. After setting these environment variables, no other configuration is needed for the HSQL in memory database.

To see how these properties files and environment variables are used, you can take a look at the classes `HibernateUtil` on the main side as well as `DataSourceBuilder`.
The `HibernateUtil` class serves as a factory for the Hibernate SessionFactory. To configure the session factory, we call the `initSessionFactory` method, passing in a `javax.sql.DataSource` instance, as well a `java.util.Properties`. Note the the `initSessionFactory` method should only be called once. The DataSource instances are created using the DataSourceBuilder's fromPropertiesFile method, which constructs a datasource using the supplied properties file, such as `hsql-jdbc.properties` or `tomcat-jdbc.properties`. The second parameter is a `java.util.Properties` instance which should contains at minimum the SQL dialect as well as the driver class for the database being configured. In addition, these extra properties can also be used to override the settings in the `hibernate.cfg.xml`.
After the session factory has been configure (using `initSessionFactory`), it can be retrieved by calling the `getSessioFactory` method in HibernateUtil. If `initSessionFactory` has not been called before the first call to `getSessionFactory`, then the session factory is configured to the tomcat database by default.

On the `test` side, the `HibernateUtil` class is replaced with `TestHibernateUtil`. This class contains one public method getSessionFactory which initializes (if needed) and returns the session factory for the HSQL database). It also creates the ADMIN schema in the in memory database before Hibernate initializes, so that Hibernate can actually create the tables in the right schema.

For easy population of the tomcat database, the main method of the `DBLoaderUtil` can be run. On the `test` side there is also the `TestDBLoaderUtil` class which is a scaled down version of `DBLoaderUtil` used in conjunction with the HSQL database for testing purposes.


### Additional resources:
sonarlint (eclipse plugin for static code analysis)<br>
eclemma (code coverage plugin for eclipse)<br>
pmd (static code analyzer plugin, monitors a variety of principles including Law of Demeter and Cyclomatic Complexity)