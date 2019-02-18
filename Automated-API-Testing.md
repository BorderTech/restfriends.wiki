# Automated API Testing Guidelines

## Prerequisites
Project API must have a `swagger.json` definition. The `swagger.josn` can be created manually (eg Swagger HUB) or generated from java classes annotated with `jax-rs`.

### Swagger and OpenAPI
`swagger` which is now known as `OpenAPI` is the industry standard fore defining REST APIs.  Automated testing tools depend on APIs being definied in swagger to auto generate code.


### Java Maven Project and `swagger`
- `my-api` module with java interfaces 
- `my-api-rest` module that annotates teh interface with `jax-rs` and generated the `swagger`.
- `my-api-rest-client` module that generates the client REST code from the generated `swagger.json`
- `my-api-rest-server` module that setups the concrete classes for the REST API (eg jersey).

TODO - Provide snippets of `maven` and `code samples`.

## RestAssured
REST Assured is a Java Domain Specific Language API for simplifying testing of RESTful web services. REST Assured API can be used to invoke REST web services and match response content to test them.

Rest Assured generates wrapper classes from the project's `swagger.json` file.

`Rest Assured` is designed to integrate with `BDD` testing tools like `Cucumber`.

## SOAPUI

## Postman

## References
- https://swagger.io/
- http://rest-assured.io/
- https://techbeacon.com/app-dev-testing/how-perform-api-testing-rest-assured
- https://www.journaldev.com/21501/rest-assured-tutorial
- https://junit.org/junit5/
- https://cucumber.io/
- http://thucydides.info/docs/articles/an-introduction-to-serenity-bdd-with-cucumber.html
- https://docs.cucumber.io/installation/java/
- https://www.soapui.org/
- https://www.getpostman.com/





