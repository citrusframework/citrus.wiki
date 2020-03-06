YAY, we have started to work on Citrus 3.0! 

This page is here to share our strategy, ideas and all major changes that are part of Citrus 3.0!

# Objectives

Citrus 3.0 is a major release and we want to take that as an opportunity to follow up with some improvements and refactoring that we are eager to do for quite some time. That being said we try to comply with your need to migrate older version to that new major release. So we take extra care to provide some migration guide and keep the breaking changes to a required level.

Here are the main objectives we have in Citrus 3.0

- [Modularize Citrus](#modularize-citrus)
- [Refactor Java DSL](#refactor-java-dsl) (Designer vs. Runner)
- [Decouple from Spring](#decouple-from-spring)
- [Update dependencies](#update-dependencies) to new major versions (Cucumber, Apache Camel, Spring Framework, ...)

## Modularize Citrus

The `citrus-core` module is the heart of the framework and contains all capabilities that Citrus has to offer. So if you include `citrus-core` as a dependency in your project you will load a lot of artifacts as transitive dependencies (e.g. from Maven central). Loading that huge amount of libraries is not a good thing especially when you do not need all features provided by Citrus (e.g. Groovy script support, Xhtml, XML validation and so on).

With `citrus-core` it is all or nothing. So we want to modularize the core module into several smaller pieces. The user can then choose the Citrus modules to include into the project or even overwrite or substitute pieces as one likes.

In Citrus 3.0 we end up with following module categories:

- [Core modules](#core-modules)
  
  API and base implementations of core Citrus features. There will be a separate `citrus-base` and `citrus-core-spring` module where latter encapsulates the Spring Framework support in Citrus.
 
- [Runtime modules](#runtime-modules)
  
  Test execution modules such as JUnit, TestNG and Cucumber representing different ways to run Citrus tests.

- [Endpoint modules](#endpoint-modules)

  Endpoints connect Citrus to a message transport like JMS, Http REST, FTP, Mail and many more. Each endpoint may provide client and/or server side implementation to exchange messages via a messaging transport. 

- [Validation modules](#validation-modules)

  When Citrus receives message content the test case is eager to verify the message content. Validation modules implement message validators and mechanisms to validate different data formats such as Json, XML, Plaintext, Binary and so on. Some validation modules also add support for verification tools such as Groovy script validation, Hamcrest and AssertJ.

- [Connector modules](#connector-modules)

  Connectors are similar to endpoints connecting Citrus to a foreign technology or framework though rather than implementing a message transport like endpoint usually do. Connectors typically provide a client side only implementation that enable Citrus to interact with a service or framework (e.g. Docker deamon, Selenium web driver).

- [Tools](#tools)

  Tooling is important and the modules in this category provide little helpers and plugins for different use cases where the usage of Citrus needs to be simplified (e.g. Maven plugins, test generators, etc.)
  
- [Catalog modules](#catalog-modules)

  A catalog in Citrus combines several other modules into a set of modules that usually get used together. The `citrus-core` module for instance combines all available validation modules, runtimes and the Citrus Spring support into a single artifact. So the user just needs to add `citrus-core` to the project and can use everything Citrus has to offer.
 
- [Vintage modules](#vintage-modules)

  We are about to take a major step in Citrus and this implies some backward incompatibilities that _"vintage"_ modules try to solve for users that still need to stick with an older version of Citrus for some reason. With these _"vintage"_ modules you can still run older test cases prior to 3.x with the new 3.x code base.

- [Utility modules](#utility-modules)

  Module in the utility category provide tooling for internal usage only. For instance this is a shared test library that is used in unit testing by several other modules. The modules are only used when building the Citrus modules. Utility modules usually are not included in a release so they won't be pushed to Maven central. 
 
The different categories in Citrus 3.x contain these modules:

#### Core modules
Module | Description
--- | ---
citrus-api         | Interfaces, enums, constants
citrus-base        | Default implementation of `citrus-api`
citrus-core-spring | Adds Spring Framework support to `citrus-base` (Bean definition parsers, Application context configuration, Autowiring in factory beans

#### Runtime modules
Module | Description
--- | ---
citrus-cucumber   | Run Citrus tests as Cucumber BDD feature files
citrus-testng     | Run tests via TestNG unit test framework
citrus-junit      | Run tests via JUnit4 unit test framework
citrus-junit5     | Run tests via JUnit5 unit test framework
citrus-main       | Run tests via Java main CLI
citrus-arquillian | Run Citrus tests with Arquillian framework

#### Endpoint modules
Module | Description
--- | ---
citrus-camel              | Interact with Apache Camel context, routes and control bus
citrus-ftp                | Connect to and simulate FTP/SFTP servers
citrus-http               | Http REST support
citrus-jdbc               | Simulate JDBC drivers, connections and transactions
citrus-jms                | Publish/consume messages on a JMS message broker
citrus-kafka              | Exchange data via Kafka messaging
citrus-jmx                | Call MBean operations and simulate MBeans
citrus-mail               | Client and server side SMTP mail support
citrus-rmi                | Call RMI via JNDI registry lookup and simulate RMI services
citrus-ssh                | Connect to servers via SSH and simulate SSH servers
citrus-vertx              | Exchange messages on the Vert.x event bus 
citrus-websocket          | Websocket support
citrus-ws                 | SOAP WebServices support including SOAP envelope handling, WSDL, WS-Security, ...
citrus-zookeeper          | Connect with Zookeeper servers
citrus-spring-integration | Exchange messages on Spring Integration message channels

#### Validation modules
Module | Description
--- | ---
citrus-validation-xml      | XML, Xpath and Xhtml message validation
citrus-validation-json     | Json and JsonPath message validation
citrus-validation-text     | Plain text message validation
citrus-validation-binary   | Validate binary message content using input streams or `base64` encoding
citrus-validation-groovy   | Adds Groovy script validation for XML, Json, SQL result set   
citrus-validation-hamcrest | Hamcrest matcher support like `assertThat(oneOf(is(foo), is(foobar)))`

#### Connector modules
Module | Description
--- | ---
citrus-docker     | Connect with Docker deamon to manage images and containers
citrus-selenium   | Connect with web driver to run web-based UI tests
citrus-kubernetes | Connect to Kubernetes cluster managing PODs services and other resources

#### Tools
Module | Description
--- | ---
citrus-restdocs       | Auto generate request/response documentation for Http REST and SOAP communication 
citrus-maven-plugin   | Maven plugins to create tests
citrus-test-generator | Create and auto generate test cases (e.g. from Swagger OpenAPI specifications)

#### Catalog modules
Module | Description
--- | ---
citrus-bom              | Bill of material holding all modules for imports
citrus-core             | Default Citrus capabilities (validation, runtime, Spring support) combined into one single module (exactly the same what you have had with previous versions)
citrus-endpoint-catalog | Combine all endpoints to a single source for endpoint builders  

#### Vintage modules
Module | Description
--- | ---
- citrus-java-dsl | Old Java DSL implementation (designer vs. runner) to be used for 2.x Java tests

#### Utility modules
Module | Description
--- | ---
- citrus-test-support | Internal helper library added as test scoped dependency for unit testing in other modules. Holds shared unit testing helpers.
