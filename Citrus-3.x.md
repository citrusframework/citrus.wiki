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

With citrus-core it is all or nothing. So we want to modularize the core module into several smaller pieces. The user can then choose the Citrus modules to include into the project or even overwrite or substitute pieces as one likes.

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
- [Tools](#tools)
- [Catalog modules](#catalog-modules)
- [Vintage modules](#vintage-modules)
- [Utility modules](#utility-modules)

Following modules are known in Citrus 3.0:

#### Core modules
- citrus-api
- citrus-base
- citrus-core
- citrus-core-spring

#### Runtime modules
- citrus-cucumber
- citrus-testng
- citrus-junit
- citrus-junit5
- citrus-main
- citrus-arquillian

#### Endpoint modules
- citrus-camel
- citrus-ftp
- citrus-http
- citrus-jdbc
- citrus-jms
- citrus-kafka
- citrus-jmx
- citrus-mail
- citrus-rmi
- citrus-ssh
- citrus-vertx
- citrus-websocket
- citrus-ws
- citrus-zookeeper
- citrus-spring-integration

#### Validation modules
- citrus-validation-xml
- citrus-validation-json
- citrus-validation-text
- citrus-validation-binary
- citrus-validation-groovy
- citrus-validation-hamcrest

#### Connector modules
- citrus-docker
- citrus-selenium
- citrus-kubernetes

#### Tools
- citrus-restdocs
- citrus-maven-plugin
- citrus-test-generator

#### Catalog modules
- citrus-bom
- citrus-core
- citrus-endpoint-catalog   

#### Vintage modules
- citrus-java-dsl

#### Utility modules
- citrus-test-support
