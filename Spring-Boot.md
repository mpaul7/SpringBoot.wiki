### AutoConfiguration
@ SpringbootApplication indicates that 
* It is a Spring context application
* It automatically enables @ Component Scan
* It enables AutoConfiguration.

### Springboot vs Spring vs Spring MVC

### What core problem Spring framework solves?
Dependency Injection (DI) and Inversion of Control (IoC).

### Who does this auto conversion of a bean to a Json format
It is handled automatically by AutoConfiguration
It also configures DispatcherServlet.

The request goes to DispatcherServlet. It knows what are all the mappings available, and route the request to appropriate method.