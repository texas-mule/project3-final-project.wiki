# Jenkins Setup
* To set up Jenkins, you need to start with ...
* Initializing Jenkins
  1. Install the Jenkins Backup Plugin
  2. Add [this file](https://1drv.ms/u/s!AlvILVXhCQpShOoll1gwtSfaypL45A?e=L8WA3P) to the server.
    - Make sure to change the file owner to tomcat
    - Make sure the file is in the folder referenced by the Backup Plugin.
  3. Use the plugin to restore the server configuration.
  4. Reload the server from disk (there should be an option on the global configuration menu).

## CI/CD Pipeline
* CI- Continuous Integration: 
  * set up GitHub webhooks to integrate with GitHub on push
* CD - Continuous Deployment/Delivery:
  * must have deployment servers set up
  ### Mule
* Mule Runtime is needed on the Jenkins server (or you might be able to get away with only a mule core dependency) from the compile stage onward.
* Mule has custom maven commands that work best with a Groovy script pipeline.
* Current setup allows for continuous deployment to Cloudhub.
  ### Microservices & Salesforce
# Database Setup
# Server Setup
