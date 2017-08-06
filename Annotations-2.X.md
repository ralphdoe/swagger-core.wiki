# Open API Specification Annotations

In order to generate the OpenAPI documentation, our -core offers a set of annotations to declare and manipulate the output. The core output is compliant with [OpenAPI Specification](https://github.com/OAI/OpenAPI-Specification/blob/3.0.0/versions/3.0.0.md). A user is not required to be familiar with the full aspects of the OpenAPI Specification in order to use it, but as a reference it may answer a few questions regarding the generated output.  

The Annotations reader only reads methods considering 3 aspects, 1. having a @Path in the method or class, 2. Having an @Operation Annotation in the method, 3. the method needs a HTTP Method, e.g. @GET, @POST, @PUT.

This page introduces the annotations provided by swagger-core. They are grouped into three - the annotation to declare the resource, the set of annotations to declare an operation, and the set of annotations that declare API models.

The documentation for each annotation is meant as an overview of its usage. Each annotation also has links to its javadocs (both on the header and at the end of the overview). The javadocs provide you with additional information about each annotation, especially dealing with some edge cases.

At the very least:

`@javax.ws.rs.Path` is required at class level (since v1.5.8) to have Swagger scan root resoure, in compliance with JAX-RS spec.

Servlets require `@Parameters` to define the method parameters whereas JAX-RS based application can utilize the basic `@XxxxParam` annotations (`@QueryParam`, `@PathParam`...).

Table of contents:
* [Quick Annotation Overview](#quick-annotation-overview)
* [Security Annotation Overview](#security-annotation-overview)
* [Resource API Declaration](#resource-api-declaration)
* [Operation Declaration](#operation-declaration)
* [Model Declaration](#model-declaration)
* [Swagger Definition](#swagger-definition)
* [Customising the Swagger Definition](#customising-the-swagger-definition)

**For your convenience, the [javadocs](http://docs.swagger.io/swagger-core/current/apidocs) are available as well.**

## Quick Annotation Overview

Name | Description
--- | ---
[@Operation](#operation) | Describes an operation or typically a HTTP method against a specific path.
[@Parameter](#parameter) | Represents a single parameter in an OpenAPI Operation.
[@Parameters](#parameters) | A wrapper to allow a list of multiple Parameter objects.
[@RequestBody](#requestBody) | Represents the body of the request in each Operation
[@ApiResponse](#apiResponse) | Represents the response of the Operation method
[@Callback](#callback) | Callback Description
[@Link](#link) | Link Description
[@LinkParameters](#linkParameters) | Link Description
[@Content](#content) | Content Description
[@Schema](#schema) | Schema Description

Name | Description
--- | ---
[@Info](#info) | General metadata for a Swagger definition
[@Contact](#contact) | Properties to describe the contact person for a Swagger definition
[@License](#license) | Properties to describe the license for a Swagger definition
[@Extension](#extension) | Adds an extension with contained properties
[@ExtensionProperty](#extensionProperty) | Adds custom properties to an extension

## Security Annotation Overview

Name | Description
--- | ---
[@SecurityRequirement](#securityRequirement) | Security Requirement Description
[@SecurityScheme](#securityScheme) | Security Scheme Description
[@OAuthFlow](#oAuthFlow) | OAuthFlow Description
[@OAuthFlows](#oAuthFlows) | OAuthFlows Description

## Operation Declaration

### [@Operation](https://github.com/OAI/OpenAPI-Specification/blob/OpenAPI.next/versions/3.0.md#operationObject)

The `@Operation` is used to declare a single operation. An operation is considered a unique combination of a path and a HTTP method.

A JAX-RS usage would be:
```java
@GET
   @Path("/findByStatus")
   @Produces("application/xml")
   @Operation(summary = "Finds Pets by status",
           description = "Multiple status values can be provided with comma seperated strings",
           responses = {
                   @ApiResponse(
                           content = @Content(mediaType = "application/json",
                                   schema = @Schema(implementation = Pet.class))),
                   @ApiResponse(
                           responseCode = "400", description = "Invalid status value"
                   )}
   )
   public Response findPetsByStatus(...) { ... }
```

The `summary` of the annotation is a short description on the API. Since this is displayed in the list of operations in Swagger-UI and the location is limited in size, this should be kept short (preferably shorter than 120 characters). The `description` allows you to give significantly more details about the operations. `response` is the return type of the method. Notice that the actual method declaration returns a `Response` but that is a general-purpose JAX-RS class and not the actual response sent to the user. If the returned object is the actual result, it can be used directly instead of declaring it in the annotation. Since we want to return a list of pets, we declare that using the `responseContainer`. Keep in mind that Java has type erasure, so using generics in the return type may not be parsed properly, and the `response` should be used directly. The `@GET` JAX-RS annotation will be used as the (HTTP) `method` field of the operation, and the `@Path` would tell us the path of the operation (operations are grouped under the same path, one for each HTTP method used).

The output would be:
```js
    "/pet/findByStatus": {
  "get": {
    "tags": [
      "pet"
    ],
    "summary": "Finds Pets by status",
    "description": "Multiple status values can be provided with comma seperated strings",
    "responses": {
      "200": {
        "description": "successful operation",
        "schema": {
          "type": "array",
          "items": {
            "$ref": "#/definitions/Pet"
          }
        }
      },
      .
      .
      .
```


**For further details about this annotation, usage and edge cases, check out the [javadocs](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/ApiOperation.html).**

###  [@ApiResponse](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/ApiResponse.html)

It's a common practice to return errors (or other success messages) using HTTP status codes. While the general return type of an operation is defined in the [@Operation](#operation), the rest of the return codes should be described using these annotations.

The `@ApiResponse` describes a concrete possible response. It cannot be used directly on the method or class/interface and needs to be included in the array value of responses inside the @Operation Annotation (whether there's one response or more).

If the response is accompanied with a body, the body model can be described as well (one model per response).

```java
@Operation(summary = "Finds Pets by status",
          description = "Multiple status values can be provided with comma seperated strings",
          responses = {
                  @ApiResponse(
                          content = @Content(mediaType = "application/json",
                                  schema = @Schema(implementation = Pet.class))),
                  @ApiResponse(
                          responseCode = "400", description = "Invalid status value"
                  )}
  )
  public Response findPetsByStatus(...){ ... }
```

In swagger-core 1.5.X, you can also add description of response headers as seen in the example above.

**For further details about this annotation, usage and edge cases, check out the javadocs, [@ApiResponse](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/ApiResponse.html))**.

### [@Parameter](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Parameter.html)

There's no need to declare an annotation for inside parameters, it extracts implicitly from the JAX-RS annotations (`@PathParam`, `@QueryParam`, `@HeaderParam`, `@FormParam` and in JAX-RS 2, `@BeanParam`). While swagger-core scans these annotations by default, the `@Parameter` can be used to add more details on the parameters or change the values as they are read from the code.

In the Swagger Specification, this translates to the [Parameter Object](https://github.com/OAI/OpenAPI-Specification/blob/3.0.0/versions/3.0.0.md#parameterObject).

The OpenAPI will pick up the `value()` of these annotations and use them as the parameter name, and based on the the annotation it will also set the parameter type.

```java
  @Operation(
                 operationId = "subscribe",
                 description = "subscribes a client to updates relevant to the requestor's account, as " +
                         "identified by the input token.  The supplied url will be used as the delivery address for response payloads",
                 parameters = {
                         @Parameter(in = "path", name = "subscriptionId", required = true,
                                 schema = @Schema(implementation = ParametersTest.SubscriptionResponse.class), style = "simple"),
                         @Parameter(in = "query", name = "formId", required = true,
                                 schema = @Schema(implementation = ParametersTest.SubscriptionResponse.class)),
                         @Parameter(in = "query", name = "explodeFalse", required = true, explode = Explode.FALSE,
                                 schema = @Schema(implementation = ParametersTest.SubscriptionResponse.class)),
                         @Parameter(in = "query", name = "explodeTrue", required = true, explode = Explode.TRUE,
                                 schema = @Schema(implementation = ParametersTest.SubscriptionResponse.class)),
                         @Parameter(in = "query", name = "explodeAvoiding", required = true, explode = Explode.TRUE,
                                 schema = @Schema(
                                         type = "int",
                                         format = "id",
                                         description = "the generated id",
                                         readOnly = true
                                 ))
                 })
```

Here we have two parameters. The first, `username` which is a part of the path. The second is the body, in this case a User object. Note that both parameters have the `required` property set to `true`. For the @PathParam, this is redundant as it is mandatory by default and cannot be overridden.

The output would be:
```js
/test:
    post:
      description: subscribes a client to updates relevant to the requestor
      operationId: subscribe
parameters:
     - name: subscriptionId
       in: path
       required: true
       style: simple
     - name: formId
       in: query
       required: true
     - name: explodeFalse
       in: query
       required: true
       explode: false
     - name: explodeTrue
       in: query
       required: true
       explode: true
     - name: explodeAvoiding
       in: query
       required: true
       schema:
         type: int
         description: the generated id
         format: id
         readOnly: true
```

**For further details about this annotation, usage and edge cases, check out the [javadocs](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Parameter.html).**

### [@ApiImplicitParam](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/ApiImplicitParam.html), [@ApiImplicitParams](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/ApiImplicitParams.html)

You may wish you describe operation parameters manually. This can be for various reasons, for example:
* Using Servlets which don't use JAX-RS annotations.
* Wanting to hide a parameter as it is defined and override it with a completely different definition.
* Describe a parameter that is used by a filter or another resource prior to reaching the JAX-RS implementation.

Since there can be several parameters to be included, the `@Parameters` allows for multiple `@Parameter` definitions.

In the OpenAPI Specification, these translate to the [Parameter Object](https://github.com/OAI/OpenAPI-Specification/blob/3.0.0/versions/3.0.0.md#parameterObject).

When defining parameters implicitly, it's important to set `name`, `dataType` and `paramType` for Swagger's definitions to be proper.

```java
@Operation(
               operationId = "subscribe",
               description = "subscribes a client to updates relevant to the requestor's account, as " +
                       "identified by the input token.  The supplied url will be used as the delivery address for response payloads",
               parameters = {
                       @Parameter(in = "path", name = "subscriptionId", required = true,
                               schema = @Schema(implementation = ParametersTest.SubscriptionResponse.class), style = "simple"),
                       @Parameter(in = "query", name = "formId", required = true,
                               schema = @Schema(implementation = ParametersTest.SubscriptionResponse.class)),
                       @Parameter(in = "query", name = "explodeFalse", required = true, explode = Explode.FALSE,
                               schema = @Schema(implementation = ParametersTest.SubscriptionResponse.class)),
                       @Parameter(in = "query", name = "explodeTrue", required = true, explode = Explode.TRUE,
                               schema = @Schema(implementation = ParametersTest.SubscriptionResponse.class)),
                       @Parameter(in = "query", name = "explodeAvoiding", required = true, explode = Explode.TRUE,
                               schema = @Schema(
                                       type = "int",
                                       format = "id",
                                       description = "the generated id",
                                       readOnly = true
                               ))
               })
               public Response subscribe(...) { ... }
```

In the above sample we can see a Servlet definition with several parameters. The `dataType` can be either a primitive or a class name. The `paramType` can be any of the parameter types that are supported by Swagger (refer to the javadocs or the spec for further details).

```js
/test:
    post:
      description: subscribes a client to updates relevant to the requestor
      operationId: subscribe
parameters:
     - name: subscriptionId
       in: path
       required: true
       style: simple
     - name: formId
       in: query
       required: true
     - name: explodeFalse
       in: query
       required: true
       explode: false
     - name: explodeTrue
       in: query
       required: true
       explode: true
     - name: explodeAvoiding
       in: query
       required: true
       schema:
         type: int
         description: the generated id
         format: id
         readOnly: true
```

**For further details about this annotation, usage and edge cases, check out the javadocs ([@Parameter](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Parameter.html), [@Parameters](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Parameters.html))**.

### [@ApiResponse](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/ApiResponse.html)

If you want to describe a response header, you can simply add it to your [@Operation](#operation) or [@ApiResponse](#apiresponses), while supplying the name of the header, a description and a type.

For example, in a given response, it would look as follows:

```java
@Operation(summary = "Find pet by ID",
         description = "Returns a pet when 0 < ID <= 10.  ID > 10 or nonintegers will simulate API error conditions",
         responses = {
                 @ApiResponse(description = "The pet", content = @Content(
                         schema = @Schema(implementation = Pet.class)
                 )),
                 @ApiResponse(responseCode = "400", description = "Invalid ID supplied"),
                 @ApiResponse(responseCode = "404", description = "Pet not found")
         })
  public Response getPetById(...) {...}
```

The json response is:

```js
/pet/{petId}:
   get:
     summary: Find pet by ID
     description: Returns a pet when 0 < ID <= 10.  ID > 10 or nonintegers will simulate API error conditions
     operationId: getPetById
     responses:
       default:
         description: The pet
         content:
           application/json:
             schema:
               $ref: '#/components/schemas/Pet'
           application/xml:
             schema:
               $ref: '#/components/schemas/Pet'
       400:
         description: Invalid ID supplied
       404:
         description: Pet not found
```

**For further details about this annotation, usage and edge cases, check out the [javadocs](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/ApiResponse.html).**

## Model Declaration

### [@ApiModel](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/ApiModel.html)

Swagger-core builds the model definitions based on the references to them throughout the API introspection. The `@ApiModel` allows you to manipulate the meta data of a model from a simple description or name change to a definition of polymorphism.

This translates to the [Schema Object](https://github.com/swagger-api/swagger-spec/blob/master/versions/2.0.md#schemaObject) in the Swagger Specification.

At its basic functionality, you an use `@ApiModel` to change the name of the model and add a description to it:
```java
@ApiModel(value="DifferentModel", description="Sample model for the documentation")
class OriginalModel {...}
```
Here we change the name of the model from OriginalModel to DifferentModel.

The output would be:
```js
 "DifferentModel": {
      "description": "Sample model for the documentation",
      .
      .
  }
```
You can also use `@ApiModel` to implement model composition, by specifying subtypes like:

```
@ApiModel(value = "Pet", subTypes = {Cat.class})
public class Pet {

}
```

An example of this scenario is available in swagger-samples:

https://github.com/swagger-api/swagger-samples/blob/master/java/java-jaxrs/src/main/java/io/swagger/sample/model/Pet.java


https://github.com/swagger-api/swagger-samples/blob/master/java/java-jaxrs/src/main/java/io/swagger/sample/model/Vehicle.java

**For further details about this annotation, usage and edge cases, check out the [javadocs](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/ApiModel.html).**

### [@ApiModelProperty](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/ApiModelProperty.html)

While swagger-core will introspect fields and setters/getters, it will also read and process JAXB annotations. The `@ApiModelProperty` allows controlling Swagger-specific definitions such as allowed values, and additional notes. It also offers additional filtering properties in case you want to hide the property in certain scenarios.

```java
  @ApiModelProperty(value = "pet status in the store", allowableValues = "available,pending,sold")
  public String getStatus() {
    return status;
  }
```

This is a simple example of adding a short description to the model property. It can also be observed that while `status` is a String, we document it as having only three possible values.

The output of it would be:
```js
  "properties": {
        ...,
        "status": {
          "type": "string",
          "description": "pet status in the store",
          "enum": [
            "available",
            "pending",
            "sold"
          ]
        }
      }
```

**For further details about this annotation, usage and edge cases, check out the [javadocs](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/ApiModelProperty.html).**

## Swagger Definition

### [@SwaggerDefinition](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/SwaggerDefinition.html)

The SwaggerDefinition annotation provides properties corresponding to many (but not all) top-level properties of the [Swagger](http://swagger.io/specification#swagger-object) object, allowing you to set these for your auto-generated definition. The annotation can be on any class scanned during the Swagger auto-configuration process, i.e. it does not have to be on a JAX-RS API class but could just be on a marker/config interface, for example:

```java
@SwaggerDefinition(
        info = @Info(
                description = "Gets the weather",
                version = "V12.0.12",
                title = "The Weather API",
                termsOfService = "http://theweatherapi.io/terms.html",
                contact = @Contact(
                   name = "Rain Moore",
                   email = "rain.moore@theweatherapi.io",
                   url = "http://theweatherapi.io"
                ),
                license = @License(
                   name = "Apache 2.0",
                   url = "http://www.apache.org/licenses/LICENSE-2.0"
                )
        ),
        consumes = {"application/json", "application/xml"},
        produces = {"application/json", "application/xml"},
        schemes = {SwaggerDefinition.Scheme.HTTP, SwaggerDefinition.Scheme.HTTPS},
        tags = {
                @Tag(name = "Private", description = "Tag used to denote operations as private")
        },
        externalDocs = @ExternalDocs(value = "Meteorology", url = "http://theweatherapi.io/meteorology.html")
)
public interface TheWeatherApiConfig {
}
```

The properties shown above will result in the corresponding metadata to be added to the generates swagger.json / swagger.yaml file

If you have multiple @SwaggerDefinition annotations they will be aggregated in the order they are found - any duplicate annotation properties will overwrite previous ones.

### [@Info](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Info.html)

The @Info annotation adds general metadata properties for a Swagger definition - corresponding to the [Info](http://swagger.io/specification#infoObject) object in the specification. As in the example above:

```java
@SwaggerDefinition(
        info = @Info(
                description = "Gets the weather",
                version = "V12.0.12",
                title = "The Weather API",
                termsOfService = "http://theweatherapi.io/terms.html",
                ...
        ),
...
```

See the [javadoc](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Info.html) for a complete list of supported properties.

### [@Contact](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Contact.html)

The @Contact annotation adds contact properties to the @Info section of a Swagger definition - corresponding to the [Contact](http://swagger.io/specification#contactObject) object in the specification. As in the example above:

```java
@SwaggerDefinition(
        info = @Info(
                ...
                contact = @Contact(
                   name = "Rain Moore",
                   email = "rain.moore@theweatherapi.io",
                   url = "http://theweatherapi.io"
                ),
                ...
        ),
...
```

See the [javadoc](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Contact.html) for a list of supported properties.

### [@License](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/License.html)

The @License annotation adds license properties to the @Info section of a Swagger definition - corresponding to the [License](http://swagger.io/specification#licenseObject) object in the specification. As in the example above:

```java
@SwaggerDefinition(
        info = @Info(
                ...
                license = @License(
                   name = "Apache 2.0",
                   url = "http://www.apache.org/licenses/LICENSE-2.0"
                )
        ),
...
```

See the [javadoc](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/License.html) for a list of supported properties.

### [@Extension](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/Extension.html)

The extension annotation allows for adding of [extension properties](http://swagger.io/specification#vendorExtensions) to a Swagger definition. It is currently supported within the  @Operation, @Info and @Tag annotations. There are two ways to use it:

```java
...
   extensions = {
       @Extension(properties = {
           @ExtensionProperty(name = "test1", value = "value1"),
           @ExtensionProperty(name = "test2", value = "value2")
       })
    }
...
```

which will result in the following json:

```js
...
   "x-test1" : "value1",
   "x-test2" : "value2"
...
```

The property name will automatically be prefixed with "x-" if it isn't done so explicitly in the annotation.

Alternatively you can name the extension:

```java
...
   extensions = {
       @Extension( name = "my-extension", properties = {
           @ExtensionProperty(name = "test1", value = "value1"),
           @ExtensionProperty(name = "test2", value = "value2")
       })
    }
...
```

which will result in the following json:

```js
...
   "x-my-extension" : {
      "test1" : "value1",
      "test2" : "value2"
   }
...
```

which wraps the contained extension properties in a JSON object.

### [@ExtensionProperty](http://docs.swagger.io/swagger-core/current/apidocs/index.html?io/swagger/annotations/ExtensionProperty.html)

An individual property within an extension - see previous [@Extension](#extension) section for examples.
