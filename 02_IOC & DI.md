
---
## 3. What is IoC (Inversion of Control) & DI (Dependency Injection) ?

**IoC is a principle in which the control of object creation and management is transferred from the application to the Spring container. Dependency Injection is one of the techniques used to achieve IoC, where the Spring container provides the required dependencies to an object instead of the object creating them itself.**

Normally, in Java, **we create objects ourselves** using the **new** keyword.

For example:
```
public class Student {

    Address address = new Address();

}
```

Here, the Student class is responsible for creating its Address object.

With Spring IoC, we give this responsibility to the Spring container.

```
@Component
public class Address {
}

@Component
public class Student {

    private final Address address;

    public Student(Address address) {
        this.address = address;
    }
}
```
Now Spring creates the objects and manages their lifecycle.

Let's see how it works.
#### 1. Your classes

#### Address.java
```
@Component
public class Address {
}
```

#### Student.java
```
@Component
public class Student {

    private final Address address;

    public Student(Address address) {
        this.address = address;
    }
}
```
Notice that we haven't used new Address() anywhere.

#### 2. Main class

```
@SpringBootApplication
public class MyApplication {

    public static void main(String[] args) {

        ApplicationContext context =
            SpringApplication.run(MyApplication.class, args);

        Student student = context.getBean(Student.class);
    }
}
```
Look carefully:

We are NOT doing this:
```
Student student = new Student(new Address());
```
Instead, we are asking Spring's container to give us the Student object.

### What happens internally?

When the application starts:
#### 1. Spring scans the classes
   
   Finds @Component on Student and Address.
#### 2. Spring creates Address
   
   Internally, it creates an Address object.
#### 3. Spring creates Student
   
   It sees that the Student constructor requires an Address.
#### 4. Spring injects Address into Student
   
   It passes the already-created Address object to the Student constructor.
#### 5. Both objects are managed by Spring
   
   They are stored in the Spring IoC container as beans.
This is called **Inversion of Control** because the control of object creation and management moves from our application code to the Spring container.

Conceptually, Spring does something equivalent to:

```
Address address = new Address();

Student student = new Student(address);
```

### Types of IoC containers in Spring:
1. BeanFactory
2. ApplicationContext

**BeanFactory and ApplicationContext are both IoC containers in Spring. BeanFactory provides basic functionality such as bean creation, dependency injection and lifecycle management. ApplicationContext extends BeanFactory functionality and provides additional features such as event handling, internationalization and resource loading. ApplicationContext also creates singleton beans eagerly by default, whereas BeanFactory generally creates them lazily. In real-world Spring Boot applications, ApplicationContext is commonly used.**

Both **BeanFactory and ApplicationContext are IoC containers** in Spring. Both are responsible for creating, configuring, and managing beans.

But ApplicationContext provides more features than BeanFactory.

Let's understand with examples.

#### 1. What is BeanFactory?
BeanFactory is the basic IoC container in Spring.

Its main responsibility is:
- Creating beans.
- Managing bean lifecycle.
- Injecting dependencies.
- Providing beans when requested.

#### 2. What is ApplicationContext?
ApplicationContext is an advanced IoC container that extends BeanFactory.

It provides all the basic bean management features, along with additional enterprise application features.

For example:
- Internationalization (i18n).
- Event handling.
- Resource loading.
- Automatic integration with Spring features.
- Eager initialization of singleton beans by default.
Example:
```
ApplicationContext context =
    new AnnotationConfigApplicationContext(AppConfig.class);

Student student =
    context.getBean(Student.class);
```

In Spring Boot, we usually get the ApplicationContext automatically when the application starts.

```
@SpringBootApplication
public class MyApplication {

    public static void main(String[] args) {

        ApplicationContext context =
            SpringApplication.run(MyApplication.class, args);

        Student student = context.getBean(Student.class);
    }
}
```

#### Understand eager vs lazy initialization

This is an important difference.

Suppose you have:
```
@Component
public class Student {

    public Student() {
        System.out.println("Student object created");
    }
}
```
With BeanFactory:

By default, the bean is created when you request it.

```
Student student =
    factory.getBean(Student.class);
```
Only then is the object created.

**With ApplicationContext:**

By default, singleton beans are created when the application context is initialized, even before you request them using `getBean()`.

This is called **eager initialization**.

You can change this behaviour using `@Lazy`.

---

**Event Handling feature in Application Context**

One part of an application can notify other parts that something has happened.

Imagine an e-commerce application.

A customer places an order. After placing the order:
- An email should be sent.
- Inventory should be updated.
- A notification should be generated.
Should the OrderService directly call all three services?

It could, but that creates tight coupling.

Spring Event Handling provides another approach.

**Step 1: Create an event**

**Step 2: Publish the event**

**Step 3: Listen to the event**

**Kafka** also handles events. But **Spring Event Handling and Apache Kafka are not the same thing**. Both follow the event-driven approach, but they work at different levels.

Let's understand the difference.

**1. Spring Event Handling**

Spring provides an event mechanism for communication between components within the same application (JVM).

Example:

An order is placed, and you want to notify the EmailService.
```
publisher.publishEvent(
    new OrderPlacedEvent("ORD101")
);
```

The EmailService listens:
```
@EventListener
public void sendEmail(OrderPlacedEvent event) {
    System.out.println("Sending email");
}
```

Here:
- OrderService publishes an event.
- EmailService receives it.
- Both are part of the same Spring application.

**2. Kafka Event Handling**

Kafka is a distributed event streaming platform.

It allows different applications or services to communicate through events, even when they run on different servers.

Here:
- Order Service publishes an event to Kafka.
- Kafka stores the event in a topic.
- Email Service consumes the event.
- Inventory Service also consumes the event.
These services can run independently on different machines.

---

**Internationalization (i18n) feature in Application Context**

Supporting multiple languages in an application.

Imagine you are developing an application used in India.
Some users prefer English, some Telugu, and some Hindi.
Instead of hardcoding messages, You maintain messages in separate property files.

---

**Resource Loading feature in Application Context**

Loading resources such as files from different locations.

Suppose your application needs to read a configuration file, image, or text file.

Spring provides the Resource abstraction to load resources from different locations.

For example:

Loading a file from the classpath
```
ApplicationContext context =
    new ClassPathXmlApplicationContext();

Resource resource =
    context.getResource("classpath:data.txt");
```

Loading a file from the filesystem
```
Resource resource =
    new FileSystemResource("C:/data/data.txt");
```

---

### DI

**Dependency Injection** is a technique used to implement **IoC**.

It means providing an object with the dependencies it needs instead of making it create those dependencies itself.

#### Types of Dependency Injection in Spring

There are three commonly discussed types:

#### 1. Constructor Injection
```
@Component
public class Student {

    private final Address address;

    public Student(Address address) {
        this.address = address;
    }
}
```

#### 2. Setter Injection
```
@Component
public class Student {

    private Address address;

    @Autowired
    public void setAddress(Address address) {
        this.address = address;
    }
}
```

#### 3. Field Injection
```
@Component
public class Student {

    @Autowired
    private Address address;
}
```

Constructor injection is generally preferred because it makes required dependencies **explicit** and supports **immutability**.

---
