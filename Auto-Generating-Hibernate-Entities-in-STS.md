## DEPRECIATED AS OF v06.18.06.27

## Step by Step Guide

1. Download the Hibernate plug-in by going to **Help** > **Eclipse Marketplace**
2. Search for JBoss Tools 4.5.1.Final & install 
3. When the “Confirm Selected Features” page appears you do not have to select all of the plugins, but **Hibernate Tools** must be selected. At minimum, before you continue with the installation you should have these selected: 
![](https://github.com/revaturelabs/trackforce/blob/master/images/AutoGenerating/installation1.png)

4. Once the plugin is installed, switch to the Hibernate perspective by clicking the ![](https://github.com/revaturelabs/trackforce/blob/master/images/AutoGenerating/PerspectiveSymbol.png) symbol in the upper right-hand corner. Then select **Hibernate** and click **Open**
5. Now, in the panel on the left, make sure the **Hibernate Configuration** tab is selected (& not the Package Explorer tab)
6. Right click within this panel & select **Add Configuration** (or select the Add Configuration icon ![](https://github.com/revaturelabs/trackforce/blob/master/images/AutoGenerating/AddConfigurationIcon.png) within the panel)
7. Name the configuration hibernate, select **Annotations (jdk 1.5+)** and Hibernate Version **5.2**. Check that under Database Connection **[Hibernate configured connection]** is selected. Under Configuration File select **Set Up** > **Create New.**
8. Enter in the path **\TrackForce\src\main\resources** then click **Next**
9. Container should have** /TrackForce/src/main/resources** 
10. File name should say **hibernate.cfg.xml** & version 5.2 should be selected
11. Fill in Driver class with **oracle.jdbc.OracleDriver**
12. The connection URL should be:       
**jdbc:oracle:thin:@trackforcedb.chueiwozbnfz.us-east-1.rds.amazonaws.com:1521:ORCL** 
but check that the URL between the @ and : is still correct for the current instance being used.
13. Fill in the Username (**trackforcedev**) and **password**. All other fields can be left blank.
14. Click **Finish**.
15. The Edit Configuration page should now look like:  
![](https://github.com/revaturelabs/trackforce/blob/master/images/AutoGenerating/editConfiguration2.png)

16. Click **Apply**.
17. In the Options tab, under Database Dialect enter **org.hibernate.dialect.Oracle12cDialect**
18. Click **Apply**.
19. In the Classpath tab, click on **Trackforce (default classpath)**, then click the **Add External JARS…** button on the right.
20. Select your jar download of the oracle jdbc 8 driver within your file system. Then click **Open**. The page should now look like this:
![](https://github.com/revaturelabs/trackforce/blob/master/images/AutoGenerating/editConfigurationClasspath3.png)

21. Click **Apply**. Click **OK**.
22. Then click the run hibernate_configuration icon’s **dropdown arrow** > **Hibernate Code Generation Configurations…**   as shown:  
![](https://github.com/revaturelabs/trackforce/blob/master/images/AutoGenerating/runGeneration4.png)

23. Fill in **trackforce_configuration** for Name. 
24. For output directory put **\TrackForce\src\main\java\**
25. Select the checkbox for **Reverse Engineer from JDBC Connection**
26. For Package put **com.revature.entity**
27. For reveng.xml select the path to hibernate.reveng.xml (this should be: **\TrackForce\src\main\resources\hibernate.reveng.xml**). This page should now look like: 
![](https://github.com/revaturelabs/trackforce/blob/master/images/AutoGenerating/codeGenerationMain5.png)

28. Click **Apply**.
29. In the Exporters tab, select the checkboxes for **Use Java 5** syntax & **Generate EJB3 annotations** in General Settings and **Domain Code (.java)** and **Hibernate XML Configuration (cfg.xml)** under Exporters. This should look like:
![](https://github.com/revaturelabs/trackforce/blob/master/images/AutoGenerating/runGenerationExporters6.png)

30. Click **Apply**.Click **Run**.
31. Check in the project. A com.revature.entity package should have been created & a class for each table in the database. For each class you must generate a SerialVersionUID (that’s what they are giving a warning about) and for each date that is generated as a Serializable datatype, you need to manually change this to Timestamp (this should only be in TfBatch, TfInterview, & TfPlacement). A hibernate.cfg.xml should also have been generated in the src/main/java folder that contains the mappings to all the entities. 

