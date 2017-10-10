Once step ahead on successful configuration for SpringBootApplication !!

Annotate class as Spring Application as below:

    @SpringBootApplication
    public class ApplicationRunner { .. } 

construct the main method as below:

    public static void main(String[] args) {
       SpringApplication.run(ApplicationRunner.class, args);
    }

Now all done for successful configuration of First Spring Boot App.

Run your application with maven goals as below:

       clean install spring-boot:run

The above goals will take care of building war file and running on Tomcat instance ( no need of tomcat installation ) 
     
     1. Download plugins for the first time. 

     2. Compiles the project. 

     3. Build the War file. 

     4. Deploy and Install's the War file on tomcat instance created by above command. 

Verify the via browser accessing: http://localhost:8080
        
         username: user

password will  be displayed on the console logs something as below:

          Using default security password: 8eca3b3f-56fa-480c-83fd-034e7e5ba7dd


All done !! Then start building application.
