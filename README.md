# Yahya's Portfolio

A personal portfolio built with **Spring Boot**, **Thymeleaf**, and **Bootstrap**. The site brings together a home page, projects, a résumé, and contact information in one application.

## Run locally

Install Git and JDK 22 or newer. The Maven compiler settings target Java 22, and the repository includes the Maven Wrapper.

```bash
git clone https://github.com/yahyeeee/my-portfolio.git
cd my-portfolio
bash ./mvnw spring-boot:run
```

On Windows, run `mvnw.cmd spring-boot:run` from Command Prompt. Then open [localhost:8080](http://localhost:8080).

## Explore the code

- [HomeController](src/main/java/com/yahye/portfolio/controller/HomeController.java) maps the home, projects, résumé, and contact routes.
- [Thymeleaf templates](src/main/resources/templates) contain the page layouts and shared navigation.
- [pom.xml](pom.xml) lists the dependencies and build settings.
