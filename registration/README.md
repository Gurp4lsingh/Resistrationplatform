# Course Registration Spring Boot Application

## Project Description
This is a simple Spring Boot web application using Spring MVC and Thymeleaf.  
It allows users to fill a registration form and view their submitted details on a confirmation page.  
No database is used; data is handled using model attributes.

## Features
- Registration form with fields: name, email, course, level
- Confirmation page displaying submitted data
- Built using Spring Boot MVC and Thymeleaf
- Basic CSS styling

## Technologies Used
- Java
- Spring Boot
- Spring MVC
- Thymeleaf
- HTML
- CSS
- Maven

## How to Run

1. Open the project in your IDE (STS, IntelliJ, or Eclipse)
2. Run the main class:
   RegistrationApplication.java
3. Open browser and go to:
   http://localhost:8080/register

## Project Structure

src
└── main
    ├── java
    │   └── com.example.registration
    │       ├── controller
    │       ├── model
    │       └── RegistrationApplication.java
    └── resources
        ├── static
        │   └── style.css
        └── templates
            ├── register.html
            └── confirmation.html

## Author
Gurpal Singh

