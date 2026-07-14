---
layout: default
title: Spring Boot Annotations
topic: springboot
chapter: Basics
---

Annotations are the backbone of Spring Boot. They replace verbose XML configuration with simple, readable markers.

## Core Annotations

### @SpringBootApplication

The entry point of every Spring Boot app. It combines three annotations:

```java
@SpringBootApplication
public class MyApp {
    public static void main(String[] args) {
        SpringApplication.run(MyApp.class, args);
    }
}
```

<div class="note">
  <strong>@SpringBootApplication</strong> = @Configuration + @EnableAutoConfiguration + @ComponentScan
</div>

### @RestController

Marks a class as a REST API controller. Every method returns data (JSON by default) instead of a view.

```java
@RestController
@RequestMapping("/api/users")
public class UserController {

    @GetMapping("/{id}")
    public User getUser(@PathVariable Long id) {
        return userService.findById(id);
    }
}
```

### @Service & @Repository

```java
@Service
public class UserService { ... }      // business logic

@Repository
public class UserRepository { ... }  // database layer
```

## Dependency Injection

```java
@RestController
public class OrderController {

    @Autowired                         // inject dependency
    private OrderService orderService;
}
```

<div class="important">
  ⚠️ <strong>Best practice:</strong> Prefer constructor injection over <code>@Autowired</code> field injection — it makes testing easier.
</div>

## Interview Questions

<div class="qa-block">
  <div class="q">Q: What is the difference between @Component, @Service, and @Repository?</div>
  <div class="a">All three are specializations of @Component and enable auto-detection via classpath scanning. @Service signals business logic, @Repository signals data access and enables exception translation. Use the most specific one for clarity.</div>
</div>

<div class="qa-block">
  <div class="q">Q: What does @SpringBootApplication do internally?</div>
  <div class="a">It enables auto-configuration (@EnableAutoConfiguration), scans for components in the current package and sub-packages (@ComponentScan), and marks the class as a configuration source (@Configuration).</div>
</div>
