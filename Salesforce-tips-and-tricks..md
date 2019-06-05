1. To create a free developer account, go to developer.salesforce.com and sign up.
  - The free developer account is limited to 2 developers (https://developer.salesforce.com/forums/?id=9060G0000005TjVQAU)
  - To add a second developer, follow the instructions here: https://help.salesforce.com/articleView?id=adding_new_users.htm&type=5
  - Set the second developer's user license to Salesforce, and profile to System Administrator.
2. To get your wsdl, type API into the quick search bar on the setup page and click API, then Generate Enterprise WSDL.
  - The instructions for generating a jar from the wsdl are here: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_quickstart_steps_import_wsdl.htm
  - The command for generating the jar requires three jar dependencies that those instructions don't mention: tools.jar which is found in the java home directory, and two that need to be downloaded from the internet: antlr-runtime-3.5.2.jar and ST-4.1.jar.
  - When you have all three of those dependencies as well as the wsdl and the force-wsc-45.0.1.jar in the same directory, you run this command in that directory: ```java -classpath force-wsc-45.0.1.jar;ST-4.1.jar;tools.jar;antlr-runtime-3.5.2.jar com.sforce.ws.tools.wsdlc enterprisewsdl.xml enterprisewsdl.jar```
  - you can change the name of the enterprisewsdl.jar as desired
3. Add the generated jar to your local maven repository with this command: ```mvn install:install-file -Dfile=enterprisewsdl.jar -DgroupId=com.revature -DartifactId=enterprisewsdl -Dversion=1.0 -Dpackaging=jar -Dgeneratepom=true```
4. Then add the dependency to your pom as follows: 
```
<dependency>
  <groupId>com.revature</groupId>
  <artifactId>proj3wsdl</artifactId>
  <version>1.0</version>
</dependency>
```


