## TrackForce
What is TrackForce?

TrackForce is a system that allows Revature management to track the lifecycle of an associate as they move through different stages such as training, selected, confirmed, and deployed. The mapped and unmapped metrics in this application allow for management to differentiate the number of associates that are mapped to a particular client from those whom are still available to be paired with a client. Within this applicattion management can also view statistics on the skill sets of associates, the number of associates sent to a particular client, and how many associates in a training batch are not mapped to a client.

## Installation Guide  
Requirements:  
* Oracle Java 8 or newer  
* Apache Maven  
* Oracle JDBC Driver  
* Apache Tomcat Web Server  

Due to Oracle's policies, the JDBC drivers are not directly included in the global Maven repository. The JDBC drivers must be downloaded from Oracle's website and installed in the local maven repository manually for each developer and deployment location. This can be done with the following command, filling in the <> with the appropriate information:  
        `mvn install:install-file -Dfile=<path-to-jdbc-jar> -DgroupId=com.oracle.jdbc -DartifactId=<driver name> -Dversion=<driver-version> -Dpackaging=jar `

Running the project requires an Apache Tomcat server to host the files and Apache Maven to build the project dependencies. As noted earlier, the JDBC drivers must be installed in the local Maven repository.  

Hibernate requires the configuration file, "hibernate.cfg.xml" to open the database connection and map the entities to database tables. This file has now been included in /resources, with only the password left out. Fill in the password and place this file in src/main/resources.   

## Database / OAuth
[Database Documentation](https://github.com/revaturelabs/trackforce/wiki/Database-Documentation)

[OAUTH Documentation](https://github.com/revaturelabs/trackforce/wiki/OAUTH-Documentation)

## Generating Code
[Auto-Generating Hibernate Entities in STS](https://github.com/revaturelabs/trackforce/wiki/Auto-Generating-Hibernate-Entities-in-STS)


