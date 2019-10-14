## Developing a REST API people want to use

Some guiding principles and tips for a REST API people want to use:

- Resources should be named as plurals (eg /users)
- Do not use verbs in URIs. (eg /createUser)
- Define operations in terms of HTTP methods: GET, POST, PUT, PATCH, DELETE
- GETs never update resources
- Use sub resources for related resources, but be careful of nesting too deeply.
- Use query parameters for advanced filtering, sorting & searching
- Aliases for common queries (eg /users/recentlyadded)
- Correct use of HTTP status codes
  - 2xxx - Success
  - 4xx - Client Error
  - 5xx - Server Error
- Consistent data envelope for payloads and error messages
  - Error: { “status” : 400,  message: “this is an error msg”, moreInfo:”” }
  - Success: {“meta” : {}, “data” : {} }
- Version your API (eg v1/users)
- Define your API via Swagger
- Be consistent

## Interesting links
- https://www.blazemeter.com/blog/five-reasons-you-should-use-openapi-swagger-for-your-apis
- https://nordicapis.com/top-specification-formats-for-rest-apis/
- https://www.nginx.com/blog/building-your-api-for-longevity-best-practices/
- https://www.nginx.com/blog/deploying-nginx-plus-as-an-api-gateway-part-1/
- https://jeffknupp.com/blog/2014/06/03/why-i-hate-hateoas/
- https://dzone.com/articles/lets-compare-jax-rs-vs-spring-for-rest-endpoints
- https://blog.mwaysolutions.com/2014/06/05/10-best-practices-for-better-restful-api/
- https://medium.com/hashmapinc/rest-good-practices-for-api-design-881439796dc9
- https://docs.microsoft.com/en-us/azure/architecture/best-practices/api-design
- https://github.com/katopz/best-practices/blob/master/best-practices-for-building-a-microservice-architecture.md
- https://swagger.io/blog/api-design/api-design-best-practices/
- https://swagger.io/blog/api-documentation/best-practices-in-api-documentation/
- https://swagger.io/resources/articles/best-practices-in-api-governance/
- https://martinfowler.com/articles/richardsonMaturityModel.html
- https://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api?source=post_page-----a346790e8a6d----------------------
- https://phauer.com/2015/restful-api-design-best-practices/?source=post_page-----a346790e8a6d----------------------
