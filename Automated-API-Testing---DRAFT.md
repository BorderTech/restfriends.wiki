# Automated API Unit Testing Guidelines - DRAFT

## TOC
  * [Overview](#overview)
  * [What should I use? (10 second answer)](#what-should-i-use---10-second-answer-)
  * [Prerequisites](#prerequisites)
  * [Maven, junit and Automated Testing](#maven--junit-and-automated-testing)
  * [Rest Assured](#rest-assured)
  * [Zerocode](#zerocode)
  * [SoapUI](#soapui)
  * [Postman](#postman)
  * [Java maven project and swagger](#java-maven-project-and-swagger)
  * [References](#references)

## Overview

Below is a summary of how [REST Assured](http://rest-assured.io/), [Zerocode](https://authorjapps.github.io/zerocode/), [SoapUI](https://www.soapui.org/) and [Postman](https://www.getpostman.com/) can be used for automated API unit testing.

A [sample API](https://github.com/BorderTech/restfriends-sample) is available demonstrating the testing tools and possible implementation styles.

## What should I use? (10 second answer)

There are many API testing tools to choose from. There is no one perfect tool and every project and development team have different needs, but here is a simple guide to which one might suit your needs:-

- If you have Java developers and/or want to use Cucumber, then RestAssured is your winner. It has excellent BDD/Cucumber integration and even if you are not a strong Java developer, the RestAssured API is easy to use.

- If you dont have Java developers, Zerocode would be the next choice. It has declarative tests (ie no coding) which are easy to create and maintain, but does come at a cost as you cannot integrate with Cucumber. It is almost "zero" code, but you still need to code a junit runner.

- Postman and SOAPUI are excellent tools for quickly testing an API. However, as they are designed to be used via an IDE they are not as easy to use in CI/CD as other tools. They both have poor BDD support and no Cucumber support.

## Prerequisites
Project API must have a [swagger.json](https://swagger.io/) definition. The `Swagger` specification is now known as `OpenAPI` and is a leading specification for defining REST APIs. The easiest way to not confuse `Swagger` and `OpenAPI` is to think of `Swagger` as being the tools to implement the `OpenAPI` specification.

Automated testing tools depend on APIs being defined in swagger to auto generate code. The `swagger.json` must be a project artifact or generated in the build. For example, in a java application a swagger file can be generated from `jax-rs` annotated classes.

## Maven, junit and Automated Testing

API unit tests must be included in the automated build of an application. A typical API unit test would include the starting and stopping of a local instance of the application API. This local instance is then used as the endpoint for the API unit tests.

```
public class ApiProjectTests {

    @BeforeClass
    public static void startTomcat() throws Exception {
        // Launch LOCAL Test server
        LdeLauncher.launchServer(false);
    }

    @AfterClass
    public static void closeTomcat() throws Exception {
        LdeLauncher.stopServer();
    }

    @Test
    public void testAPI() {
      // Rest Assured, SOAPUI Tests go here....
    }

}
```

## Rest Assured
[REST Assured](http://rest-assured.io/) is a Java Domain Specific Language API for simplifying testing of RESTful web services. REST Assured API can be used to invoke REST web services and match response content to test them.

You can easily use REST Assured to validate the response:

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

Rest Assured is designed to integrate with BDD testing tools like Cucumber.

Rest Assured plugins can be used to generate wrapper classes from the project's `swagger.json` file which simplifies even further invoking a REST service.

Refer to [Getting started](https://github.com/rest-assured/rest-assured/wiki/GettingStarted), [Usage Guide](https://github.com/rest-assured/rest-assured/wiki/Usage), [Rest Assured and Cucumber](https://www.baeldung.com/cucumber-rest-api-testing)

### PROs
- Easy to use Java API that is designed for testing
- BDD and Cucumber Support
- Given, When, Then Syntax
- Generate REST Client from swagger.json to make writing tests even easier

### CONs
- Requires Java skills

## Zerocode
[Zerocode](https://authorjapps.github.io/zerocode/) makes it easy to create and maintain automated tests with absolute minimum overhead for REST,SOAP, Kafka, DB services and more.

It is a light-weight, simple and extensible open-source framework for writing test intentions in simple JSON format that facilitates both declarative configuration and automation. The framework manages the step-chaining, request payload handling and response assertions at the same time, same place using JSON Path.

```
{
	"scenarioName": "Retrieve Application OK",
	"steps": [
		{
			"name": "get_app",
			"url": "/api/v1/app/123",
			"operation": "GET",
			"request": {
			},
			"assertions": {
				"status": 200,
				"body": {
					"data": {
						"applicationId": "123"
					}
				}
			}
		}
	]
}
```

### PRO
- Declarative testing (ie no coding)
- BDD Support
- Includes Kafka support

### CON
- No Cucumber support
- Does require a junit runner to be coded

## SoapUI
[SoapUI](https://www.soapui.org/) is an API Testing Tool that provides the ability to do functional, load, security and compliance tests.

SoapUI is traditionally used via its desktop IDE. The IDE allows you to import a `swagger.json` file into a `Project` and then create specific `test suites` and `test steps` for an API. The project file created by the IDE can be put under source control and used in automated testing. SoapUI projects can be run via `ant` and `maven`. Projects can also be created manually via java code. The manually generated project file can also be used in the IDE.

SoapUI does not play as nicely with BDD and Cucumber as Rest Assured. However, SoapUI tests can still be used in the `glue` code for a `feature`.

When using SoapUI as the automated test tool, it is important the SoapUI project file is maintained and updated in the project source. If testers use the SoapUI Ide and not update the project file under source control, then all the benefits of automated testing are lost.

### Run SoapUI via junit

A junit runner can be used to run a SoapUI project. 

```
    @Test
    public void runSoapProject() throws Exception {
        // Check override
        String baseUrl = Config.getInstance().getString("av.test.api.base.url", LdeLauncher.getProvider().getBaseUrl());
        // Run SOAPUI project
        SoapUITestCaseRunner runner = new SoapUITestCaseRunner();
        runner.setProjectFile("SampleRestProject.xml");
        runner.setEndpoint(baseUrl);
        runner.setJUnitReport(true);
        runner.setPrintReport(true);
        runner.setOutputFolder("target/soapui");
        runner.run();
    }
}
```

### Run SoapUI via maven plugin

A SoapUI project file can be run via a maven plugin pointing to a particular end point. Before running these tests, a local instance of the Application API must be available. This can be handled a lot more easily using the junit runners.

```
<plugin>
    <groupId>com.smartbear.soapui</groupId>
    <artifactId>soapui-maven-plugin</artifactId>
    <version>5.4.0</version>
        <configuration>
           <projectFile>${basedir}/SampleRestProject.xml</projectFile>
        </configuration>
        <executions>
            <execution>
                <id>SoapUI-Test</id>
                <phase>integration-test</phase>
                <goals>
                    <goal>test</goal>
                </goals>
            </execution>
       </executions>
</plugin>
```

### Manually create SoapUI Project

Sample code on creating a SoapUI project manually. Below is a typical example of starting a local instance of the application API and running the manual SoapUI tests.

```
public class SoapUiManualProjectApiTest {

    private static final String JSON_URL = "target/swagger-json/swagger.json";

    @BeforeClass
    public static void startTomcat() throws Exception {
        // Launch LOCAL Test server
        LdeLauncher.launchServer(false);
        // Check override
        String baseUrl = Config.getInstance().getString("av.test.api.base.url", LdeLauncher.getProvider().getBaseUrl());
        // Setup SOAPUI Project
        SoapUiUtil.initProject(baseUrl, JSON_URL);
    }

    @AfterClass
    public static void closeTomcat() throws Exception {
        LdeLauncher.stopServer();
        // Save SOAPUI project
        SoapUiUtil.saveAsProject("target/AvRestProject.xml");
        SoapUiUtil.resetProject();
    }

    @Test
    public void sampleTest() throws Exception {

        // Add Test case
        WsdlTestCase testCase = SoapUiUtil.getOrCreateTestCase("Test Retrieve Application");

        // Create Test Step
        TestStepConfig testStepConfig = SoapUiUtil.createTestStep("retrieveApplication", "restTestStepOK");
        RestTestRequestStep step = (RestTestRequestStep) testCase.addTestStep(testStepConfig);
        // Set parameters
        step.setPropertyValue("id", "Request33");

        // Assertions
        ValidHttpStatusCodesAssertion statusAssertion = (ValidHttpStatusCodesAssertion) step.addAssertion(ValidHttpStatusCodesAssertion.ID);
        statusAssertion.setCodes("200");

        // Run Test
        SoapUiUtil.executeTestStep(testCase, step);

        Assert.assertEquals("Assertions are Valid", Assertable.AssertionStatus.VALID, step.getAssertionStatus());

        // Check response
        RestTestRequest req = step.getTestRequest();
        Application appl = SoapUiUtil.extractApplication(req.getResponse());
        Assert.assertEquals("Valid ID", "Request33", appl.getApplicationId());
    }

}
```
### PRO
- IDE support
- CI/CD support via maven plugin
- Can be used by non developers

### CON
- Poor BDD and Cucumber support if tests manually coded
- Complex API when coding via JAVA API
- SOAPUI java dependencies are in their own repro instead of maven central
- Designed to be used in IDE, so not as easy to use in CI/CD

## Postman
Similar to [SoapUI](https://www.soapui.org/), [Postman](https://www.getpostman.com/) is an IDE based API testing tool.

It is easy to use and generate tests for a REST API.

Automated testing with Postman can be achieved by using [Newman](https://learning.getpostman.com/docs/postman/collection_runs/command_line_integration_with_newman/). Newman is a command line Collection Runner for Postman. It allows you to run and test a Postman Collection directly from the command line. It is built with extensibility in mind so that you can easily integrate it with your continuous integration servers and build systems.

Newman runs on Node, therefore to include Newman in maven builds we need to make use of the frontend-maven-plugin.

When using Postman as the automated test tool, it is important the Postman collection and location files are maintained and updated in the project source. If testers use the Postman Ide and not update the project file under source control, then all the benefits of automated testing are lost.

However, Postman does not have any support for Cucumber and Feature files.

### Running Postman via Newman in Maven

#### pom.xml
```
<build>
    <plugins>
         ....
            <!-- STOP and START Local REST Server -->
            <plugin>
                <groupId>com.github.bordertech.lde</groupId>
                <artifactId>lde-exec-maven-plugin</artifactId>
                <version>1.0.2</version>
                <executions>
                    <!-- START -->
                    <execution>
                        <id>start-lde</id>
                        <goals>
                            <goal>start</goal>
                        </goals>
                    </execution>
                    <execution>
                        <id>stop-lde</id>
                        <goals>
                            <goal>stop</goal>
                        </goals>
                    </execution>
                </executions>
            </plugin>

            <!-- Install NODE, NPM and Newman -->
            <plugin>
                <groupId>com.github.eirslett</groupId>
                <artifactId>frontend-maven-plugin</artifactId>
                <version>1.6</version>

                <!-- Install NODE and NPM -->
                <executions>
                    <execution>
                        <id>install node and npm</id>
                        <goals>
                            <goal>install-node-and-npm</goal>
                        </goals>
                        <phase>generate-resources</phase>
                        <configuration>
                            <nodeVersion>${nodejs.version}</nodeVersion>
                            <npmVersion>${npmjs.version}</npmVersion>
                            <nodeDownloadRoot>${node.download.root}</nodeDownloadRoot>
                            <npmDownloadRoot>${npm.download.root}</npmDownloadRoot>
                            <npmRegistryURL>${npm.registry.url}</npmRegistryURL>
                        </configuration>
                    </execution>

                    <!-- Install the NPM modules we need from package.json -->
                    <execution>
                        <id>npm install</id>
                        <goals>
                            <goal>npm</goal>
                        </goals>
                        <phase>generate-resources</phase>
                        <configuration>
                            <arguments>install</arguments>
                            <npmRegistryURL>${npm.registry.url}</npmRegistryURL>
                        </configuration>
                    </execution>
                </executions>
            </plugin>

            <!-- Run NEWMAN -->
            <plugin>
                <groupId>org.codehaus.mojo</groupId>
                <artifactId>exec-maven-plugin</artifactId>
                <version>1.6.0</version>
                <executions>
                    <!-- Run newman -->
                    <execution>
                        <id>newman-tests</id>
                        <phase>integration-test</phase>
                        <goals>
                            <goal>exec</goal>
                        </goals>
                        <configuration>
                            <skip>false</skip>
                            <executable>${nodejs.dir}/node</executable>
                            <commandlineArgs>
${basedir}/node_modules/newman/bin/newman.js run ${basedir}/src/test/resources/TEST.postman_collection.json -e
${basedir}/src/test/resources/LOCALTEST.postman_environment.json
-r junit --reporter-junit-export ${basedir}/target/test-results.xml --disable-unicode</commandlineArgs>
                        </configuration>
                    </execution>
                </executions>
            </plugin>
```
#### package.json to install Newman
```
{
    "name": "test-av-api",
    "version": "1.0.0",
    "dependencies": {
        "newman": "4.1.0"
    }
}
```
### PRO
- Easy to use IDE
- Quickly create tests
- Jenkins CI/CD support via Newman

### CON
- Poor BDD support
- No Cucumber support
- Designed to be used in IDE, so not as easy to use in CI/CD

## Java maven project and swagger
Example project structure with API defined in a java module using `jax-rs` annotations:-
- `my-api` module with java interfaces 
- `my-api-rest` module that annotates the interface with `jax-rs` and generated the `swagger`.
- `my-api-rest-client` module that generates the client REST code from the generated `swagger.json`
- `my-api-rest-server` module that implements the concrete classes for the REST API (eg jersey).

TODO - Provide snippets of `maven` and `code samples`.

## References
### Swagger
- https://swagger.io/
- https://swagger.io/tools/open-source/getting-started/
- https://www.openapis.org/
- https://swagger.io/blog/api-strategy/difference-between-swagger-and-openapi/

### Automation Tools
- http://rest-assured.io/
- https://authorjapps.github.io/zerocode/
- https://www.soapui.org/
- https://www.getpostman.com/
- https://junit.org/junit5/

### Rest Assured
- [Getting started](https://github.com/rest-assured/rest-assured/wiki/GettingStarted)
- [Usage Guide](https://github.com/rest-assured/rest-assured/wiki/Usage)
- [Rest Assured and Cucumber](https://www.baeldung.com/cucumber-rest-api-testing)

### Zerocode
- [Home site](https://authorjapps.github.io/zerocode/)
- [wiki](https://github.com/authorjapps/zerocode/wiki)
- [Zerocode testing](https://github.com/authorjapps/zerocode/wiki/What-is-Zerocode-testing)
- [Kafka support](https://github.com/authorjapps/zerocode/wiki/Kafka-Testing-Introduction)

### SOAPUI
- [SOAPUI and junit](https://www.soapui.org/test-automation/junit/junit-integration.html)
- [Getting started](https://www.soapui.org/soapui-101-beginners-guide-api-testing.html)
- [Overview](https://smartbear.com/product/ready-api/soapui/overview/)
- [SOAPUI and BDD](https://selenium-qa.com/2018/03/23/soapui-with-bdd-cucumber/)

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

### API Tips
- https://www.blazemeter.com/blog/five-reasons-you-should-use-openapi-swagger-for-your-apis
- https://nordicapis.com/top-specification-formats-for-rest-apis/
- https://www.nginx.com/blog/building-your-api-for-longevity-best-practices/
- https://www.nginx.com/blog/deploying-nginx-plus-as-an-api-gateway-part-1/
- https://jeffknupp.com/blog/2014/06/03/why-i-hate-hateoas/
- https://dzone.com/articles/lets-compare-jax-rs-vs-spring-for-rest-endpoints

### APIs Best Practice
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

### Are you mocking me?
- http://wiremock.org/
- https://docs.pact.io/
- https://site.mockito.org/
