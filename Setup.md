# Jenkins Setup
* To set up Jenkins, you need to start with ...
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
