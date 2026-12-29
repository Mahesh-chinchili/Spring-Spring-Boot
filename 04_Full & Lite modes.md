## What is the difference between @Bean in a @Configuration class and @Bean in a @Component class ?

---

The main difference between using `@Bean` inside a `@Configuration` class versus a `@Component` class is **how Spring manages method calls between** `@Bean` **methods**.

Both approaches register the objects returned by @Bean methods in the Spring IoC container. However, their behavior differs because of Spring's configuration class proxying.

**1.** `@Bean` **inside a** `@Configuration` **class**
   
Spring uses a CGLIB proxy to intercept calls between @Bean methods.

This behavior is called **Full** `@Configuration` **mode**.

Example:

```
@Configuration
public class AppConfig {

    @Bean
    public Engine engine() {
        return new Engine();
    }

    @Bean
    public Car car() {
        return new Car(engine());
    }
}
```

What happens?
1. Spring creates a CGLIB proxy of AppConfig.
2. When Spring invokes car(), it encounters engine().
3. The proxy intercepts the engine() call.
4. Instead of creating a new Engine, Spring returns the existing singleton bean from the container.
Therefore:

```
car.getEngine() == context.getBean(Engine.class)
```

```
true
```

You get the same singleton Engine instance.


**2.** `@Bean` **inside a** `@Component` **class**
   
Spring does not apply full `@Configuration` class proxying to an ordinary `@Component`.

This is called **Lite** `@Bean` **mode**.

Example:

```
@Component
public class AppConfig {

    @Bean
    public Engine engine() {
        return new Engine();
    }

    @Bean
    public Car car() {
        return new Car(engine());
    }
}
```

What happens?
1. Spring discovers both @Bean methods.
2. Spring registers their returned objects as beans.
3. However, calling engine() directly from car() is an ordinary Java method call.
4. A new Engine object is created.

Therefore:
```
car.getEngine() == context.getBean(Engine.class)
```

```
false
```

You get two different Engine instances.


## what is CGLIB proxy .

**CGLIB proxy is a dynamically generated subclass of an existing Java class that intercepts method calls and adds additional behavior without modifying the original class.**

In Spring, CGLIB is commonly used to intercept method calls for features such as:
- `@Configuration` bean method interception.
- `@Transactional`.
- `@Cacheable`.
- Method-level security.
  
Let's understand it step by step.

### 1. What exactly does CGLIB do?
   
Suppose you have this Java class:
```
public class PaymentService {

    public void pay() {
        System.out.println("Processing payment");
    }
}
```

CGLIB can dynamically generate a subclass similar to this:

```
public class PaymentService$$SpringCGLIB
        extends PaymentService {

    @Override
    public void pay() {

        System.out.println("Before method");

        super.pay();

        System.out.println("After method");
    }
}
```

This is a conceptual representation, not the actual generated source code.

When you call:
```
PaymentService service = context.getBean(PaymentService.class);

service.pay();
```

The actual object can be the generated CGLIB subclass.

### How does Spring use CGLIB in @Configuration?

Consider this example:
```
@Configuration
public class AppConfig {

    @Bean
    public Engine engine() {
        System.out.println("Creating Engine");
        return new Engine();
    }

    @Bean
    public Car car() {
        return new Car(engine());
    }
}
```

Spring creates a CGLIB-enhanced subclass of `AppConfig`.

Conceptually:
```
class AppConfig$$SpringCGLIB extends AppConfig {

    @Override
    public Engine engine() {

        // Check whether Engine bean already exists
        // If yes, return existing bean

        // Otherwise, execute original method
        return super.engine();
    }
}
```

Now consider:

```
@Bean
public Car car() {
    return new Car(engine());
}
```

When `car()` calls `engine()`:
1. The call goes through the CGLIB override.
2. Spring checks its bean container.
3. If the `Engine` singleton already exists, Spring returns that instance.
4. Otherwise, Spring creates and registers it.
   
That's why you don't accidentally create multiple singleton instances through direct `@Bean` method calls.
