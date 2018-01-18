Requirements:  
* Oracle Java 8 or higher  
* Apache Maven  
* Oracle JDBC Driver (ojdbc8) 
* Oracle Database 12c or higher  
* Apache Tomcat 7 or higher
* Node.js 
* Angular 4 or higher

Due to Oracle's policies, the JDBC drivers are not directly included in the global Maven repository. The JDBC drivers must be downloaded from Oracle's website and installed in the local maven repository manually for each developer and deployment location. This can be done with the following command, filling in the <> with the appropriate information:  
        `mvn install:install-file -Dfile=<path-to-jdbc-jar> -DgroupId=com.oracle.jdbc -DartifactId=<driver name> -Dversion=<driver-version> -Dpackaging=jar `

The current version of the jdbc is listed in your maven POM file.

Running the project requires an Apache Tomcat server to host the files and Apache Maven to build the project dependencies. As noted earlier, the JDBC drivers must be installed in the local Maven repository. In addition there is a configurable properties file for establishing a Tomcat-JDBC Datasource and Connection Pool. Please note: the EC2 can only handle up to 50 connections at any one time.

The front-end of the application is served using an Angular server defaulted to localhost 4200. This configuration then sends requests to the back-end Java side via REST using port 8085. To run the front end in developer mode you need node_modules on your local machine. Simply download Node.js and enter the following: 
<br>`npm install -g @angular/core `
<br>` ng new <project name> `
<br>` cd <project name> `
<br>` npm install `

For Mac and Linux users: you may need higher permissions to run this operation. try adding the `sudo` command before installing.

Now that your project is built simply run `ng serve` or `npm start` to begin serving the Angular application on 4200.

Hibernate requires the configuration file, "hibernate.cfg.xml" to open the database connection and map the entities to database tables. This file has now been included in your maven project resources folder. The application is ready to be run after all dependencies are gathered. Simply set your environment variables for TRACKFORCE_DB_URL, TRACKFORCE_DB_USERNAME, and HBM_PW_ENV for your databases' url, username, and password respectively.