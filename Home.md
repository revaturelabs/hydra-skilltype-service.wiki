# Hydra-skilltype-service
This service is responsible for managing the skilltypes. A skilltype is the over-arching subject matter of a Revature batch. For example, Java, Pega, and Business Analysis are all skilltypes. The skilltype bean is as follows:

* SkillType
  * Integer skillTypeId
  * String skillTypeName
  * String skillTypeDescription
  * Boolean isActive

## Other beans managed by this service
* SkillTypeLookup: Lookup bean between skilltypes and buckets.

## Issues
* Swagger has been removed to allow tests to pass since Swagger is interfering with loading ApplicationContext. Suggested solution is to mock the desired Swagger beans using Mockito or a similar mocking framework.

## For further iterations
* Adding endpoint tests. REST-assured framework is suggested for this. For example of usage, check testing suite in Hydra-Question-Service.
* Adding integration testing between services. This requires both services to be running and adequate RabbitMQ configuration.