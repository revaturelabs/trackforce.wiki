Requirements:  
* Oracle Java 8 or newer  
* Apache Maven  
* Oracle JDBC Driver  
* Oracle Database 12c or newer  
* Apache Tomcat 9

Due to Oracle's policies, the JDBC drivers are not directly included in the global Maven repository. The JDBC drivers must be downloaded from Oracle's website and installed in the local maven repository manually for each developer and deployment location. This can be done with the following command, filling in the <> with the appropriate information:  
        `mvn install:install-file -Dfile=<path-to-jdbc-jar> -DgroupId=com.oracle.jdbc -DartifactId=<driver name> -Dversion=<driver-version> -Dpackaging=jar `

Running the project requires an Apache Tomcat server to host the files and Apache Maven to build the project dependencies. As noted earlier, the JDBC drivers must be installed in the local Maven repository.  

Hibernate requires the configuration file, "hibernate.cfg.xml" to open the database connection and map the entities to database tables. This file has now been included in /resources, with only the password left out. Fill in the password and place this file in src/main/resources.   