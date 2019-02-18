# Automated API Testing Guidelines

## Prerequisites
Project API must have a `swagger.json` definition. The `swagger.josn` can be created manually (eg Swagger HUB) or generated from java classes annotated with `jax-rs`.

### Swagger and OpenAPI
`swagger` which is now known as `OpenAPI` is the industry standard fore defining REST APIs.  Automated testing tools depend on APIs being definied in swagger to auto generate code.


### Java Maven Modules that use `swagger`
- Maven module (eg `my-api`) with java interfaces 
- Maven module (eg `my-api-rest`) that annotates teh interface with `jax-rs` and generated the `swagger`.
- Maven module (eg `my-api-rest-client`) that generates the client REST code from the generated `swagger.json`
- Maven module (eg `my-api-rest-server`) that setups the concrete classes for the REST API (eg jersey).

TODO - Provide snippets of `maven` and `code samples`.

## RestAssured
REST Assured is a Java Domain Specific Language API for simplifying testing of RESTful web services. REST Assured API can be used to invoke REST web services and match response content to test them.

`Restassured` provides generated wrapper classes for testing APIs. The generated code is derived from the project's `swagger.json` file. This makes writing unit tests (eg JUNIT) that call REST services very easy and testing for appropaite the response codes and body content.

`Restassured` is designed to fit nicely into `BDD` testing and `Cucumber`.


## References
- https://swagger.io/
- http://rest-assured.io/
- https://techbeacon.com/app-dev-testing/how-perform-api-testing-rest-assured
- https://www.journaldev.com/21501/rest-assured-tutorial
- https://junit.org/junit5/
- https://cucumber.io/
- http://thucydides.info/docs/articles/an-introduction-to-serenity-bdd-with-cucumber.html
- https://docs.cucumber.io/installation/java/
- https://docs.cucumber.io/installation/java/
- https://www.soapui.org/
- https://www.getpostman.com/





