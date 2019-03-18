# Automated API Testing Guidelines

## Prerequisites
Project API must have a [swagger.json](https://swagger.io/) definition. The `swagger.json` can be created manually (eg [Swagger HUB](https://swagger.io/tools/swaggerhub/)) or generated from java classes annotated with `jax-rs`.

### Swagger and OpenAPI
`Swagger` which is now known as `OpenAPI` is the industry standard for defining REST APIs.  Automated testing tools depend on APIs being defined in swagger to auto generate code.

## Rest Assured
[REST Assured](http://rest-assured.io/) is a Java Domain Specific Language API for simplifying testing of RESTful web services. REST Assured API can be used to invoke REST web services and match response content to test them.

You can easily use REST Assured to validate interesting things from the response:
```
@Test
public void test_client_resource_returns_200_with_expected_id() {
    when().
            get("/clients/{id}", 6).
    then().
            statusCode(200).
            body("client.clientId", equalTo(6));
}
```

`Rest Assured` is designed to integrate with `BDD` testing tools like `Cucumber`.

`Rest Assured` plugins can be used to generate wrapper classes from the project's `swagger.json` file which simplifies even further invoking a REST service.

Refer to [Getting started](https://github.com/rest-assured/rest-assured/wiki/GettingStarted), [Usage Guide](https://github.com/rest-assured/rest-assured/wiki/Usage), [Rest Assured and Cucumber](https://www.baeldung.com/cucumber-rest-api-testing)

## SOAPUI

## Postman

## Java maven project and swagger
Example project structure with API defined in a java module using `jax-rs` annotations:-
- `my-api` module with java interfaces 
- `my-api-rest` module that annotates thd interface with `jax-rs` and generated the `swagger`.
- `my-api-rest-client` module that generates the client REST code from the generated `swagger.json`
- `my-api-rest-server` module that setups the concrete classes for the REST API (eg jersey).

TODO - Provide snippets of `maven` and `code samples`.
## References
### Swagger
- https://swagger.io/
- https://swagger.io/tools/open-source/getting-started/
- https://www.openapis.org/

### Automation Tools
- http://rest-assured.io/
- https://www.soapui.org/
- https://www.getpostman.com/
- https://junit.org/junit5/

### Rest Assured
- [Getting started](https://github.com/rest-assured/rest-assured/wiki/GettingStarted)
- [Usage Guide](https://github.com/rest-assured/rest-assured/wiki/Usage)
- [Rest Assured and Cucumber](https://www.baeldung.com/cucumber-rest-api-testing)

### BDD, Cucumber, Serenity
- https://cucumber.io/
- http://www.thucydides.info/#/
- http://thucydides.info/docs/articles/an-introduction-to-serenity-bdd-with-cucumber.html
- https://docs.cucumber.io/installation/java/

### Testing Pyramid
- https://martinfowler.com/bliki/TestPyramid.html
- https://martinfowler.com/articles/practical-test-pyramid.html
- https://medium.com/@timothy.cochran/test-pyramid-the-key-to-good-automated-test-strategy-9f3d7e3c02d5
- https://willowtreeapps.com/ideas/test-early-test-often-automation-testing-with-the-test-pyramid

### Automation Best Practice
- https://smartbear.com/learn/automated-testing/best-practices-for-automation/
- https://saucelabs.com/blog/test-automation-best-practices
- https://www.blazemeter.com/blog/top-15-ui-test-automation-best-practices-you-should-follow
- https://www.testingexcellence.com/best-practices-for-continuous-testing-in-agile/
- https://www.testingexcellence.com/bdd-guidelines-best-practices/
- https://www.blazemeter.com/blog/qa-automation-pipeline-learn-how-to-build-your-own
- https://techbeacon.com/app-dev-testing/how-perform-api-testing-rest-assured
- https://techbeacon.com/app-dev-testing/efficient-api-testing-how-get-started-rest-assured
- https://www.journaldev.com/21501/rest-assured-tutorial
- https://dzone.com/articles/testing-rest-apis-with-rest-assured-1
- https://martinfowler.com/articles/enterpriseREST.html
- https://martinfowler.com/articles/mocksArentStubs.html


### RESTful APIs Best Practice
- https://blog.mwaysolutions.com/2014/06/05/10-best-practices-for-better-restful-api/
- https://medium.com/hashmapinc/rest-good-practices-for-api-design-881439796dc9
- https://docs.microsoft.com/en-us/azure/architecture/best-practices/api-design
- https://github.com/katopz/best-practices/blob/master/best-practices-for-building-a-microservice-architecture.md
- https://swagger.io/blog/api-design/api-design-best-practices/
- https://swagger.io/blog/api-documentation/best-practices-in-api-documentation/
- https://swagger.io/resources/articles/best-practices-in-api-governance/
- https://martinfowler.com/articles/richardsonMaturityModel.html

### jax-rs
- https://dzone.com/articles/an-introduction-to-jax-rs-annotations-part-1
- https://examples.javacodegeeks.com/enterprise-java/rest/jax-rs-annotations-explained/
- https://www.javatpoint.com/jax-rs-annotations-example
- https://github.com/swagger-api/swagger-core/wiki/Swagger-Core-JAX-RS-Project-Setup-1.5.X
- https://www.baeldung.com/jax-rs-spec-and-implementations





