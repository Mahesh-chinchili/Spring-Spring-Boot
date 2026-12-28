# Spring & Spring Boot Questions



## 4. What is Spring Bean ?

**A Spring Bean is an object that is instantiated, configured, and managed by the Spring IoC container. Spring manages its lifecycle and provides dependency injection to connect beans with each other.**

A Spring Bean is simply an object that is created, managed, and maintained by the Spring IoC (Inversion of Control) container.

### Difference between Java Object and Spring Bean

|Java Object	       |                                         Spring Bean|
|---|---|
|Created using `new` or another mechanism	                    |Created and registered by Spring|
|Lifecycle managed by your code or another framework        |	Lifecycle managed by Spring|

**Important**: Every Spring Bean is a Java object, but every Java object is NOT a Spring Bean.

- In Spring Framework, **@Component, @Service, @Repository**, and **@Controller** are all **Spring stereotype annotations**.

All four annotations tell Spring that a class should be detected during component scanning and registered as a Spring Bean.

The main difference is their purpose and responsibility in an application.

|Annotation|	Purpose|	Layer|
|---|---|---|
|@Component|	General-purpose Spring Bean|	Any layer |
|@Service |	Handles business logic	| Service layer |
|@Repository|	Handles database operations	| DAO/Persistence layer |
|@Controller|	Handles web requests and returns views|	Presentation layer|

### Difference between @Component and @Bean

**@Component is a class-level annotation used to make a class eligible for automatic Spring component scanning. Whereas @Bean is a method-level annotation used inside a configuration class to explicitly register the object returned by that method in the Spring IoC container. We generally use @Component for our own application classes and @Bean for third-party classes or when we need custom object creation logic.**
  
The main difference between @Component and @Bean is **where and how you tell Spring to create an object and manage it as a Spring Bean**.

Both register objects in the Spring IoC container, but they work differently.

**1. @Component**

`@Component` is applied directly to a **Java class**.

It tells Spring:

"Detect this class during component scanning, create its object, and manage it as a Spring Bean."

Example:
```
import org.springframework.stereotype.Component;

@Component
public class Student {

    public void display() {
        System.out.println("Hello Student");
    }
}
```

Here:
- @Component is placed above the class.
- Spring detects the class through component scanning.
- Spring creates the Student object.
- Spring manages its lifecycle.

**2. @Bean**

`@Bean` is applied to a method inside a **configuration class**.

It tells Spring:

"The object returned by this method should be registered as a Spring Bean."

Example:
```
@Configuration
public class AppConfig {

    @Bean
    public Student student() {
        return new Student();
    }
}
```

Here:
- @Configuration identifies the configuration class.
- @Bean tells Spring to register the returned object.
- student() creates and returns the Student object.
- Spring manages the returned object.

**Real-time example**

Imagine you are developing a Spring Boot application and need to use a third-party library.

Suppose the library provides this class:
```
public class PaymentClient {

    public void makePayment() {
        System.out.println("Payment successful");
    }
}
```

You cannot modify this class to add `@Component` because it belongs to a third-party library.

What do you do?

Use `@Bean`.

```
@Configuration
public class PaymentConfig {

    @Bean
    public PaymentClient paymentClient() {
        return new PaymentClient();
    }
}
```

Now Spring manages the PaymentClient object.

You can inject it wherever needed:
```
@Service
public class PaymentService {

    private final PaymentClient paymentClient;

    public PaymentService(PaymentClient paymentClient) {
        this.paymentClient = paymentClient;
    }
}
```

### NoUniqueBeanDefinitionException

Suppose you have an interface
```
public interface PaymentService {

    void makePayment();
}
```

Notice that we haven't added `@Component` here.

Why? Because an interface cannot be instantiated directly. Spring needs a concrete implementation to create an object.

Create two implementation classes
Both classes implement the same interface.

**Implementation 1:**
```
@Component
public class GooglePayService implements PaymentService {

    @Override
    public void makePayment() {
        System.out.println("Payment through Google Pay");
    }
}
```
**Implementation 2:**
```
@Component
public class PhonePeService implements PaymentService {

    @Override
    public void makePayment() {
        System.out.println("Payment through PhonePe");
    }
}
```
Here:
- @Component tells Spring to register GooglePayService as a bean.
- @Component tells Spring to register PhonePeService as a bean.
- Both beans implement PaymentService.

Now inject the interface into another class
```
@Service
public class PaymentController {

    private final PaymentService paymentService;

    public PaymentController(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```
Now comes the problem.

Spring finds two beans:
1. GooglePayService
2. PhonePeService
   
Both implement `PaymentService`.

**Which one should Spring inject?**

Spring cannot automatically choose one. Without further configuration, it throws:

`NoUniqueBeanDefinitionException`

**How do we solve this?**

There are two commonly used approaches.

**Approach 1: @Primary**

Use `@Primary` on the implementation you want Spring to prefer by default.
```
@Component
@Primary
public class GooglePayService implements PaymentService {

    public void makePayment() {
        System.out.println("Google Pay");
    }
}
```

```
@Component
public class PhonePeService implements PaymentService {

    public void makePayment() {
        System.out.println("PhonePe");
    }
}
```
Now:

```
@Service
public class PaymentController {

    private final PaymentService paymentService;

    public PaymentController(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
}
```

Spring injects `GooglePayService` because it has `@Primary`.

**Approach 2: @Qualifier**

Use `@Qualifier` when you explicitly want a particular implementation.
```
@Service
public class PaymentController {

    private final PaymentService paymentService;

    public PaymentController(
        @Qualifier("phonePeService") PaymentService paymentService) {

        this.paymentService = paymentService;
    }
}
```

Spring injects `PhonePeService`.

Why `phonePeService`?

By default, Spring uses the class name with its first letter converted to lowercase as the bean name.
- `GooglePayService` → `googlePayService`
- `PhonePeService` → `phonePeService`

---

## 5. Bean scopes in Spring

In Spring Framework, **Bean Scope defines how many instances of a Spring Bean are created and how long those instances are available within the container or application context**.

In simple words:

Bean scope answers two questions:
1. How many objects of a bean should Spring create?
2. When should those objects be reused or created again?

Spring supports **6 bean scopes**.

**Types of Bean Scopes**

|Scope|	Meaning|
|---|---|
|Singleton|	Only one bean instance per Spring IoC container|
|Prototype|	A new bean instance every time it is requested from the container|
|Request|	One bean instance per HTTP request|
|Session|	One bean instance per HTTP session|
|Application|	One bean instance per ServletContext|
|WebSocket|	One bean instance per WebSocket session|

Let's understand each with examples.

**1. Singleton Scope**

**Default Bean scope** in Spring is **Singleton**.

Singleton means Spring creates only **one instance of a bean per Spring IoC container** and reuses that instance whenever the bean is requested.

Example:
```
@Component
@Scope("singleton")
public class StudentService {

}
```

Now suppose:
```
StudentService s1 = context.getBean(StudentService.class);
StudentService s2 = context.getBean(StudentService.class);

System.out.println(s1 == s2);
```

Output:
```
true
```

Why?

Because both variables refer to the same bean instance.

**Real-world example:**
- A shared configuration service.
- A stateless business service.

**2. Prototype Scope**

Prototype means Spring creates a **new bean instance every time the bean is requested from the container**.

Example:
```
@Component
@Scope("prototype")
public class StudentService {

}
```

Now:
```
StudentService s1 = context.getBean(StudentService.class);
StudentService s2 = context.getBean(StudentService.class);

System.out.println(s1 == s2);
```

Output:
```
false
```

Why?

Because Spring creates two different objects.

**Real-world example:**
- A separate report-generation object for each operation.
- A temporary processing object that maintains its own state.

**Important**: Spring creates prototype beans but does not manage their complete destruction lifecycle. The client is responsible for cleanup of resources after receiving them.

**3. Request Scope**

Request scope means Spring creates **one bean instance for each HTTP request**.

Example:
```
@Component
@RequestScope
public class RequestData {

}
```

Suppose two users send HTTP requests:
- User A sends request 1 → Object A created.
- User B sends request 2 → Object B created.
- 
Each HTTP request gets its own object.

**Real-world example:**
- Storing request-specific user information.
- Storing request tracking or correlation IDs.

**4. Session Scope**

Session scope means Spring creates **one bean instance for each HTTP session**.

Example:
```
@Component
@SessionScope
public class UserSession {

}
```

Suppose:
- User A logs in → Session A gets an object.
- User A sends another request in the same session → Same object is reused.
- User B logs in → Session B gets a different object.
  
**Real-world example:**
- Shopping cart information.
- User-specific session preferences.

### Important interview questions

**Q1. What is the difference between Singleton and Prototype?**

|Singleton|	Prototype|
|---|---|
|One instance per container|	New instance for each container lookup|
|Same object is reused|	Different objects are created|
|Default scope|	Must be explicitly configured|

**Q2. Does Singleton mean only one object in the entire JVM?**

No. It means one instance per Spring IoC container, not one instance across the entire JVM.

**Q3. Does Spring destroy Prototype beans automatically?**

Spring does not manage their complete destruction lifecycle. Cleanup is the client's responsibility.

**Q4. What happens if a Singleton bean injects a Prototype bean?**

This is a particularly important interview question.

Suppose:
```
@Component
@Scope("prototype")
public class Student {
}
```

And:

```
@Component
public class College {

    @Autowired
    private Student student;

}
```

Many beginners assume that every time they access `College`, Spring will create a new `Student`.

That is incorrect.

Because College is Singleton by default, Spring creates it once and injects a Prototype Student during its creation. That same Student instance remains inside College.

If you need a fresh Prototype instance each time, you need an approach such as `ObjectProvider<Student>`.

---

### Singleton scope in an e-commerce application:

**Singleton = One shared bean instance per Spring IoC container.**

Spring creates the object once and reuses it wherever required.

**Use case 1: ProductService**
Imagine 10,000 users are browsing products at the same time.

All users need product-related operations:
- Get product details.
- Search products.
- Get product prices.
- Check product availability.

You don't need to create a new ProductService object for every user.

You can use one shared instance.
```
@Service
@Scope("singleton")
public class ProductService {

    public Product getProduct(Long id) {
        // Fetch product details
        return null;
    }

    public List<Product> getAllProducts() {
        // Fetch all products
        return null;
    }
}
```

**Important real-world concept: Singleton does not mean thread-safe:**

This is something you must understand before working on a real Spring Boot project.

Suppose you create this Singleton service:

```
@Service
public class OrderService {

    private String customerName;

    public void placeOrder(String name) {
        this.customerName = name;

        System.out.println(customerName);
    }
}
```

Imagine two users place orders simultaneously.
- User A sets `customerName = "Rahul"`.
- User B sets `customerName = "Amit"`.
User A might unexpectedly see Amit's name because both requests are accessing the same object.

This is a **race condition.**

**Correct approach:**

Keep request-specific data in local variables instead of mutable shared instance variables.

```
@Service
public class OrderService {

    public void placeOrder(String customerName) {

        System.out.println(customerName);

    }
}
```

Now each method invocation has its own local variable.

**Approaches to handle race condition**
1. **Approach 1**: Avoid instance variables for request-specific data (Best approach)
    **Solution**: Use local variables.
2. **Approach 2:** Use synchronized
   **Disadvantage:** It can reduce performance when many threads compete for the same lock.
3. **Approach 3:** Use AtomicInteger
4. **Approach 4:** Use Database Transactions and locking


### Very Imp real-world scenario you have to understand.

**real-world scenario**

Suppose you develop an e-commerce application and deploy it on one server.
- Amit opens your application on his laptop.
- Rahul opens your application on his laptop.
- Both access the same deployed application.

Both users are accessing the same Spring ApplicationContext.
Their laptops do not create separate Spring ApplicationContexts.

**What happens with your code?**

```
@Component
public class ReportGenerator {

    private String username;

    public void generateReport(String username) {

        this.username = username;

        System.out.println("Generating report for " + this.username);
    }
}
```

Spring creates one `ReportGenerator` object because its default scope is Singleton.

Now imagine:

**Amit sends a request:**
```
generateReport("Amit");
```

The shared object's username becomes Amit.

**Rahul sends a request:**
```
generateReport("Rahul");
```

The same object's username becomes Rahul.

If both requests execute simultaneously, one can overwrite the other's value.

This is a race condition.

**When do different ApplicationContexts exist?**

There are situations where separate ApplicationContexts are created.

**Example 1: Two separate application deployments**

|Server 1 | Server 2|
|---|---|
|Application A * Context A    | Application B * Context B|
|Each deployment has its own JVM/application context in this example.|

Each application creates and manages its own Singleton beans.

**Example 2: Multiple application instances**

Suppose you deploy three instances of your Spring Boot application behind a load balancer.

Each instance has its own JVM and ApplicationContext.

Each will have its own Singleton `ReportGenerator`.

So, Singleton means one instance per Spring IoC container, not one instance across all servers.

**How should you write your ReportGenerator?**

For your particular example, the best solution is to **avoid** storing request-specific information in **instance variables**.
```
@Component
public class ReportGenerator {

    public void generateReport(String username) {

        System.out.println("Generating report for " + username);
    }
}
```

Now Amit and Rahul can safely use the same Singleton bean because each method invocation has its own local parameter.


### Prototype scope in an e-commerce application

**Prototype = Spring creates a new bean instance every time the bean is requested from the container.**

Unlike Singleton, every container lookup gets a different object.

**Use case 1: InvoiceGenerator**
Imagine 100 customers place orders.

Each customer needs a separate invoice containing:
- Customer name.
- Order ID.
- Product details.
- Quantity.
- Total amount.
- Tax details.
  
You don't want invoice-generation state from one order to mix with another.

You can use Prototype scope.
```
@Component
@Scope("prototype")
public class InvoiceGenerator {

    private String orderId;
    private String customerName;

    public void generateInvoice(String orderId,
                                String customerName) {

        this.orderId = orderId;
        this.customerName = customerName;

        System.out.println("Generating invoice for " + customerName);
    }
}
```

Now inject it using ObjectProvider:

```
@Service
public class OrderService {

    @Autowired
    private ObjectProvider<InvoiceGenerator> invoiceProvider;

    public void createOrder() {

        InvoiceGenerator invoice1 = invoiceProvider.getObject();

        invoice1.generateInvoice("ORD101", "Rahul");

        InvoiceGenerator invoice2 = invoiceProvider.getObject();

        invoice2.generateInvoice("ORD102", "Amit");
    }
}
```

Here:
- Order ORD101 gets a new InvoiceGenerator.
- Order ORD102 gets another InvoiceGenerator.
- Both objects maintain independent state.

---

