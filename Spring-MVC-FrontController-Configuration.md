Here is the question how to configure Spring MVC in SpringBoot Application.

In the Revision 6) of this repository.

A Complete integration and code clean up as per advance provided by Spring Boot.

1. No web.xml & dispatcher-servlet.xml
2. Required a main class ( **extends SpringBootServletInitializer** )
3. Invoke static run method in SpringApplication 

EX:
>
  	import org.springframework.boot.SpringApplication;  
	import org.springframework.boot.autoconfigure.EnableAutoConfiguration;        
	import org.springframework.boot.autoconfigure.SpringBootApplication;        
	import org.springframework.boot.builder.SpringApplicationBuilder;        
	import org.springframework.boot.web.support.SpringBootServletInitializer;        
	import org.springframework.context.annotation.ComponentScan; 
       
	@EnableAutoConfiguration 
	@SpringBootApplication   
	@ComponentScan({ "org.app.controllers" })  
	public class ApplicationRunner extends SpringBootServletInitializer { 
		@Override   
		protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {            
	            return application.sources(ApplicationRunner.class);        
		}        
		public static void main(String[] args) {        
	            SpringApplication.run(ApplicationRunner.class, args);        
		}        
	}        

Run ApplicationRunner class:

Now Spring Boot will perform the action internally.

1. Invokes configured web server.
      Here it is tomcat. 
      <dependency>
 	<groupId>org.springframework.boot</groupId>
 	<artifactId>spring-boot-starter-tomcat</artifactId>
 	<scope>provided</scope>
     </dependency>
2. Webserver will run with application with out context path.
3. Services can be accessed with actions or mapping name directly.
      >ex: localhost:8080                // will results in default page.  
          localhost:8080/response       // will find the service mapped with "response"