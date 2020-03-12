Our work on Citrus 3.0 has begun and this page is here to collect migration steps that users need to perform when upgrading from former Citrus versions.

## Spring integration endpoints

The Spring integration message channel endpoint is no longer the default endpoint implementation used by server components. The new default is the DirectEndpoint.

Because of this we have moved the Spring integration message channel endpoint implementation from `citrus-core` to a separate module called `citrus-spring-integration`.

```xml
<dependency>
  <groupId>com.consol.citrus</groupId>
  <artifactId>citrus-spring-integration</artifactId>
  <version>${citrus.version}</version>
</dependency>
```

When you keep using `citrus-core` as dependency in your project it already includes the new `citrus-spring-integration` module as dependency so you do not need to adjust anything here.

In case you are using the XML Spring bean configuration in Citrus you have to change the XML namespaces though.

#### Citrus 2.x
```xml
<beans xmlns="http://www.springframework.org/schema/beans"
     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
     xmlns:citrus="http://www.citrusframework.org/schema/config"
     xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
                         http://www.citrusframework.org/schema/config http://www.citrusframework.org/schema/config/citrus-config.xsd">

  <citrus:channel-endpoint id="fooEndpoint"
                           channel="foo"/>

  <citrus:channel-sync-endpoint id="fooSyncEndpoint"
                           channel="foo"/>

  <citrus:channel id="foo" capacity="5"/>

</beans>
```

#### Citrus 3.0
```xml
<beans xmlns="http://www.springframework.org/schema/beans"
     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
     xmlns:citrus="http://www.citrusframework.org/schema/config"
     xmlns:citrus-si="http://www.citrusframework.org/schema/spring-integration/config"
     xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
                         http://www.citrusframework.org/schema/config http://www.citrusframework.org/schema/config/citrus-config.xsd
                         http://www.citrusframework.org/schema/spring-integration/config http://www.citrusframework.org/schema/spring-integration/config/citrus-spring-integration-config.xsd">

  <citrus-si:channel-endpoint id="fooEndpoint"
                           channel="foo"/>

  <citrus-si:channel-sync-endpoint id="fooSyncEndpoint"
                           channel="foo"/>

  <citrus-si:channel id="foo" capacity="5"/>

</beans>
```

Notice that the components have been moved out of the default namespace `xmlns:citrus="http://www.citrusframework.org/schema/config"` to a new one `xmlns:citrus-si="http://www.citrusframework.org/schema/spring-integration/config"`.

As an alternative you can also use the new direct endpoint implementation that is now located in the default Citrus configuration namespace.

#### New DirectEndpoint
```xml
<beans xmlns="http://www.springframework.org/schema/beans"
     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
     xmlns:citrus="http://www.citrusframework.org/schema/config"
     xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
                         http://www.citrusframework.org/schema/config http://www.citrusframework.org/schema/config/citrus-config.xsd">

  <citrus:direct-endpoint id="fooEndpoint"
                           queue="foo"/>

  <citrus:direct-sync-endpoint id="fooSyncEndpoint"
                           queue="foo"/>

  <citrus:queue id="foo"/>

</beans>
```

## TestReporter

The test reporter interface has changed in its signature and way of working.