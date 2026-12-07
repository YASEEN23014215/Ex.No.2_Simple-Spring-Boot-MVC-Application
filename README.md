# Exp_2_Simple-Spring-Boot-MVC-Application
NAME : YASEEN F


REG NO:212223220126



## Aim

To develop a simple Spring Boot MVC (Model-View-Controller) application that uses a controller to handle HTTP requests, a model to pass data, and a view (Thymeleaf) to render dynamic HTML pages.

## Algorithm

1. Create a new Spring Boot project using Spring Initializr.
2. Add the following dependencies:
    - Spring Web
    - Thymeleaf
3. Set up the project structure:
    - Create the main class annotated with `@SpringBootApplication`.
    - Create a controller class using `@Controller`.
    - Add HTML templates under `src/main/resources/templates`.
4. Create a controller:
    - Define a method to handle HTTP GET requests using `@GetMapping`.
    - Return a view name (HTML page name) from the controller.
    - Pass data to the view using the `Model` object.
5. Create a model, if needed:
    - Define a simple POJO class if you need to pass structured data to the view.
6. Create view pages using Thymeleaf:
    - Create an HTML file inside the templates folder.
    - Use Thymeleaf syntax such as `${name}` to render dynamic content.
7. Run the application from your IDE or command line.
8. Open a browser and navigate to http://localhost:8080/.

## Program

```text
spring-mvc-demo/
├── src/
│   └── main/
│       ├── java/
│       │   └── com.example.mvc/
│       │       ├── MvcApplication.java
│       │       └── HomeController.java
│       └── resources/
│           ├── templates/
│           │   └── index.html
│           └── application.properties
└── pom.xml
```

### pom.xml
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
	</build>

</project>

```

### MvcApplication.java

```java
package com.example.mvc;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class MvcApplication {

	public static void main(String[] args) {
		SpringApplication.run(MvcApplication.class, args);
	}

}
```

### HomeController.java

```java
package com.example.mvc;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;

@Controller
public class HomeController {

    @GetMapping("/")
    public String homePage(Model model) {
        model.addAttribute("message", "Welcome to Spring Boot MVC!");
        return "index";
    }
}
```

### index.html

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
	<head>
		<title> Welcome to Spring Boot MVC</title>
	</head>
	<body>
		<h1 th:text="${message}">Default Message</h1>
	</body>
</html>
```

### application.properties

```properties
spring.application.name=mvc
```

## Output

<img width="1000" height="500" alt="image" src="https://github.com/user-attachments/assets/e7268fca-570d-49bb-9d68-3fd056cbfe29" />

## Result

Thus the development of a simple Spring Boot MVC application is completed successfully

