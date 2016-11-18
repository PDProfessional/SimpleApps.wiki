##How to access
send a GET or POST request by using [RESTClient](https://addons.mozilla.org/ja/firefox/addon/restclient/).

http://*********:9080/SimpleJAXRSWeb/jaxrs/example


##Preparation
Nothing


##Expected log output
GET case
[11/17/16 9:31:56:089 PST] 00000082 SystemOut     O simple.jaxrs.SimpleJAXRSService.sayHello()
POST case
[11/17/16 9:40:45:668 PST] 00000083 SystemOut     O simple.jaxrs.SimpleJAXRSService.sayHellowithName() :STSC


##What needs to be implemented?

SimpleJAXRSApplication.java --- Application subclass

SimpleJAXRSService.java --- Service class

web.xml -- add JAX-RS servlet and its servlet mapping. Then, register the application subclass as the servlet init parameter.

    <?xml version="1.0" encoding="UTF-8"?>
    <web-app xmlns="http://java.sun.com/xml/ns/javaee" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_3_0.xsd" version="3.0">
	<display-name>SimpleJAXRSWeb</display-name>
	<servlet>
		<description>
		JAX-RS Tools Generated - Do not modify</description>
		<servlet-name>JAX-RS Servlet</servlet-name>
		<servlet-class>com.ibm.websphere.jaxrs.server.IBMRestServlet</servlet-class>
		<init-param>
			<param-name>javax.ws.rs.Application</param-name>
			<param-value>simple.jaxrs.SimpleJAXRSApplication</param-value>
		</init-param>
		<load-on-startup>1</load-on-startup>
		<enabled>true</enabled>
		<async-supported>false</async-supported>
	</servlet>
	<servlet-mapping>
		<servlet-name>JAX-RS Servlet</servlet-name>
		<url-pattern>/jaxrs/*</url-pattern>
	</servlet-mapping>
    </web-app>



