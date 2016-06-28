# SOAP Web Service with Spring using Maven

First you set up a basic build script. You can use any build system you like when building apps with Spring, but the code you need to work with Maven is included here. If you’re not familiar with Maven, refer to Building Java Projects with Maven.

**1. Create the directory structure**

In a project directory named "myWebService", create the following subdirectory structure; for example, with `mkdir -p src/main/java/hello` on *nix systems:

**2. Generate pom.xml **

At the root directory "myWebService"

**3. Include dependecies for Maven in pom.xml**

The project you create needs to include spring-ws-core as a dependency in your build file as well as wsdl4j.
`<dependency>`
	`<groupId>org.springframework.boot</groupId>`
	`<artifactId>spring-boot-starter-ws</artifactId>`
`</dependency>`
`<dependency>`
	`<groupId>wsdl4j</groupId>`
	`<artifactId>wsdl4j</artifactId>`
`</dependency>`

**4. Create an XML schema to define the domain**

The web service domain is defined in an XML schema file (XSD) that Spring-WS will export automatically as a WSDL.

Create an XSD file with operations to return a country’s name, population, capital and currency:

`src/main/resources/countries.xsd`

**5. Include plugins for Maven in pom.xml**

Generate domain classes based on an XML schema

The next step is to generate Java classes from the XSD file. The right approach is do this automatically during build time using a maven or gradle plugin.

**6. Get to the code**

_* Create country repository: class `CountryRepository` at `src/main/java/hello`_

In order to provide data to the web service, create a country repository. In this guide you create a dummy country repository implementation with hardcoded data.

_* Create country service endpoint: class `CountryEndpoint` at `src/main/java/hello` _

To create a service endpoint, you only need a POJO with a few Spring WS annotations to handle the incoming SOAP requests.

> `@Endpoint` registers the class with Spring WS as a potential candidate for processing incoming SOAP messages.
> `@PayloadRoot` is then used by Spring WS to pick the handler method based on the message’s namespace and localPart.
> `@RequestPayload` indicates that the incoming message will be mapped to the method’s request parameter.
> The `@ResponsePayload` annotation makes Spring WS map the returned value to the response payload.

_* Configure web service beans_

Create a new class with Spring WS related beans configuration: class `WebServiceConfig` at `src/main/java/hello` 

Spring WS uses a different servlet type for handling SOAP messages: `MessageDispatcherServlet`. It is important to inject and set ApplicationContext to MessageDispatcherServlet. Without that, Spring WS will not detect Spring beans automatically.
By naming this bean `messageDispatcherServlet`, it does not replace Spring Boot’s default DispatcherServlet bean.
`DefaultMethodEndpointAdapter` configures annotation driven Spring WS programming model. This makes it possible to use the various annotations like `@Endpoint` mentioned earlier.
`DefaultWsdl11Definition` exposes a standard WSDL 1.1 using XsdSchema
It’s important to notice that you need to specify bean names for MessageDispatcherServlet and `DefaultWsdl11Definition`. Bean names determine the URL under which web service and the generated WSDL file is available. In this case, the WSDL will be available under `http://<host>:<port>/ws/countries.wsdl`.

> This configuration also uses the WSDL location servlet transformation servlet.setTransformWsdlLocations(true). If you visit `http://localhost:8080/ws/countries.wsdl`, the soap:address will have the proper address. If you instead visit the WSDL from the public facing IP address assigned to your machine, you will see that address instead.

_* Make the application executable_

Although it is possible to package this service as a traditional WAR file for deployment to an external application server, the simpler approach demonstrated below creates a standalone application. You package everything in a single, executable JAR file, driven by a good old Java main() method. Along the way, you use Spring’s support for embedding the Tomcat servlet container as the HTTP runtime, instead of deploying to an external instance.

`src/main/java/hello/Application.java`

> `@SpringBootApplication` is a convenience annotation that adds all of the following:
> `@Configuration` tags the class as a source of bean definitions for the application context.
> `@EnableAutoConfiguration` tells Spring Boot to start adding beans based on classpath settings, other beans, and various property settings.
> Normally you would add @EnableWebMvc for a Spring MVC app, but Spring Boot adds it automatically when it sees spring-webmvc on the classpath. This flags the application as a web application and activates key behaviors such as setting up a DispatcherServlet.
> `@ComponentScan` tells Spring to look for other components, configurations, and services in the the hello package, allowing it to find the HelloController.
> The main() method uses Spring Boot’s SpringApplication.run() method to launch an application. Did you notice that there wasn’t a single line of XML? No web.xml file either. This web application is 100% pure Java and you didn’t have to deal with configuring any plumbing or infrastructure.

**7. Build an executable JAR**

* Create package: `mvn clean package` this will create in `target/gs-producting-web-service-0.1.0.jar` or `gs-producting-web-service-0.1.0.war `depending on the type of packaging defined on the `pom.xml`

**8. Run the application**

You can run the application using `mvn spring-boot:run`. Or you can build the JAR file with `mvn clean package` and run the JAR by typing:

`java -jar target/gs-soap-service-0.1.0.jar`

 The procedure above will create a runnable JAR. You can also opt to build a classic WAR file instead.

> The application will use the: http://localhost:8080 

Here you can find the WSDL

**9. Generate Request**

Now that the application is running, you can test it. Create a file `request.xml` in the root directory `myWebApplication` containing the following SOAP request:

`<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/"`
				  `xmlns:gs="http://spring.io/guides/gs-producing-web-service">`
   `<soapenv:Header/>`
   `<soapenv:Body>`
      `<gs:getCountryRequest>`
         `<gs:name>Spain</gs:name>`
      `</gs:getCountryRequest>`
   `</soapenv:Body>`
`</soapenv:Envelope>`

**10. Test the application**

In a console where is located the request.xml execute a curl

`curl --header "content-type: text/xml" -d @request.xml http://localhost:8080/ws`

**11. Get the result on the console**

`<?xml version="1.0"?>`
`<SOAP-ENV:Envelope xmlns:SOAP-ENV="http://schemas.xmlsoap.org/soap/envelope/">`
  `<SOAP-ENV:Header/>`
  `<SOAP-ENV:Body>`
    `<ns2:getCountryResponse xmlns:ns2="http://spring.io/guides/gs-producing-web-service">`
      `<ns2:country>`
        `<ns2:name>Spain</ns2:name>`
        `<ns2:population>46704314</ns2:population>`
        `<ns2:capital>Madrid</ns2:capital>`
        `<ns2:currency>EUR</ns2:currency>`
      `</ns2:country>`
    `</ns2:getCountryResponse>`
  `</SOAP-ENV:Body>`
`</SOAP-ENV:Envelope>`

> NOTE: Odds are that the output will be a compact XML document instead of the nicely formatted one shown above. If you have xmllib2 installed on your system, you can curl <args above> > output.xml | xmllint --format output.xml see the results formatted nicely.
