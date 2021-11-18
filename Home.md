https://www.tutorialsteacher.com/ioc/dependency-injection

**What is Spring Framework and how it works?**

Spring is a powerful lightweight application development framework used for Java Enterprise Edition (JEE). In a way, it is a framework of frameworks because it provides support to various frameworks such as Struts, Hibernate, Tapestry, EJB, JSF, etc. The framework in a broader sense can be defined as a structure using which you can solve many technical problems. You can say that the Spring Framework is a comprehensive tool for supporting applications using Java programming language.

_Source_: https://www.edureka.co/blog/spring-tutorial/

**Inversion of control (IOC)**

The basic concept of the Dependency Injection or Inversion of Control is that, programmer do not need to create the objects, instead just describe how it should be created. No need to directly connect your components and services together in program, instead just describe which services are needed by which components in a configuration file/xml file. The Spring IOC container is then responsible for binding it all up.

**Definition** : https://java2blog.com/introduction-to-spring-framework/

https://www.journaldev.com/2888/spring-tutorial-spring-core-tutorial

https://www.journaldev.com/2461/spring-ioc-bean-example-tutorial

https://www.journaldev.com/16966/spring-annotations

_**IoC**_ : Definition1 : Inversion of Control is a principle in software engineering by which the control of objects or portions of a program is transferred to a container or framework. It’s most often used in the context of object-oriented programming.

Definition2: Inversion of control is the principle where the control flow of a program is inverted that is, instead of the programmer controlling the flow of a program, the external sources (framework, services, other components) take control of it.

_**Reference**_ : http://www.baeldung.com/inversion-control-and-dependency-injection-in-spring

The _org.springframework.beans.factory.BeanFactory_ is the actual representation of the Spring _**IoC**_
Container  that is responsible for containing and otherwise managing the aforementioned beans.
The _**BeanFactory**_ interface is the central _**IoC**_ container interface in Spring. Its responsibilities include
Instantiating or sourcing application objects, configuring such objects, and assembling the dependencies
between these objects.

There are a number of implementations of the BeanFactory interface that come supplied straight out-of-the-box
with Spring. The most commonly used _**BeanFactory**_ implementation is the _**XmlBeanFactory**_ class. This
implementation allows you to express the objects that compose your application, and the doubtless rich
interdependencies between such objects, in terms of XML. The _**XmlBeanFactory**_ takes this XML configuration metadata and uses it to create a fully configured system or application.

For _**BeanFactory**_ implementation class is _**XmlBeanFactory**_.
For _**ApplicationContext**_ there is no need of Resource.
_**ApplicationContext**_ context = new _**ClassPathXmlApplicationContext(“bean.xml”)**_;

**How to configure lazy beans in ApplicationContext:** https://javabydeveloper.com/using-spring-lazy-annotation/<br/>
**Inner Bean:** https://stackoverflow.com/questions/40042493/what-are-inner-beans-in-spring<br/>
## Circular Dependency:
https://www.logicbig.com/tutorials/spring-framework/spring-core/circular-dependencies.html<br/>
https://www.javacodemonk.com/handle-unresolved-circular-dependency-in-spring-core-cd11b997


**::::::::::::::::::::Explanation of ContextLoaderListner and DispatcherServlet::::::::::::::::::::**

https://howtodoinjava.com/spring-mvc/contextloaderlistener-vs-dispatcherservlet/

https://www.codesenior.com/en/tutorial/Spring-ContextLoaderListener-And-DispatcherServlet-Concepts

https://javabeat.net/spring-mvc-application-context/

**Spring aware interfaces** : http://javainsimpleway.com/spring-aware-interfaces-for-beans/

## Spring Bean Life Cycle:
https://howtodoinjava.com/spring-core/spring-bean-life-cycle/