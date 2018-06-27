Requirements:  
* Oracle Java 8 or higher  
* Apache Maven  
* Oracle JDBC Driver (ojdbc8) 
* Oracle Database 12c or higher  
* Apache Tomcat 7 or higher
* Node.js 
* Angular 6 or higher

### 1. Install JDBC
Due to Oracle's policies, the JDBC drivers are not directly included in the global Maven repository. The JDBC drivers must be downloaded from Oracle's website and installed in the local maven repository manually for each developer and deployment location. This can be done with the following command, filling in the <> with the appropriate information:  
        `mvn install:install-file -Dfile=<path-to-jdbc-jar> -DgroupId=com.oracle.jdbc -DartifactId=<driver name> -Dversion=<driver-version> -Dpackaging=jar `

The current version of the jdbc is listed in your maven POM file.

### 2. Configure Connection Pool
Running the project requires an Apache Tomcat server to host the files and Apache Maven to build the project dependencies. As noted earlier, the JDBC drivers must be installed in the local Maven repository. In addition there is a configurable properties file for establishing a Tomcat-JDBC Datasource and Connection Pool. 

Please note: the EC2 can only handle up to 50 connections at any one time, so adjust the connection pooling parameters accordingly. Additionally, you cannot alter sessions while logged in as an admin on the database, so management of connections is crucial. 

Too many DB connections will result in "-1" error codes in your server applications.
To solve this, have a pipeline person follow these instructions:

> Login to the medium EC2. Run “ps aux” to look through processes. Find the application process with a command like “/usr/java/jdk1.8.0_161/bin/java -Djava.util.logging.config.file=/home/ec2-user/tomcat/ap”
“sudo kill “ its process id. You’ll then need to navigate to tomcat, sudo rm -r  the deployed application folder, and then trigger another Jenkins build.


### 3. Install Angular
The front-end of the application is served using an Angular server defaulted to localhost 4200. This configuration then sends requests to the back-end Java side via REST using port 8085. To run the front end in developer mode you need node_modules on your local machine. Simply download Node.js and run `npm install` in your NGTrackforce folder, then `ng serve` to deploy it locally. 

For Mac and Linux users: you may need higher permissions to run this operation. try adding the `sudo` command before installing.

Now that your project is built simply run `ng serve` to begin serving the Angular application on 4200.
It's worth being aware of `ng build --base-href /NGTrackForce/ --prod --aot true` to check for potential build errors before you send the code up.

For running headless browser tests locally install the launcher then run the tests
<br>`npm install --save-dev karma-phantomjs-launcher `
<br>` ng test --single-run --browsers PhantomJS `  

### Database Configuration
To configure hibernate, we used the standard 'hibernate.cfg.xml', with the sensitive information obscured by directly accessing system variables. The 'hibernate.properties' is for configuring C3P0, our connection pool management dependency.
