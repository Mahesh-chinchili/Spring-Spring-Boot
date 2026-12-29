## What is Self-invocation problem in transaction ?

---

This is one of the most frequently asked Spring interview questions.

Consider:

```
@Service
public class EmployeeService {

    public void processEmployee() {
        saveEmployee();
    }

    @Transactional
    public void saveEmployee() {
        System.out.println("Saving employee");
    }
}
```

You might assume that calling `processEmployee()` will automatically start a transaction when it calls `saveEmployee()`.

**That's incorrect in Spring's default proxy-based transaction management.**

Why?

Because the call is:

```
Controller
   |
   v
CGLIB Proxy
   |
   v
processEmployee()
   |
   v
this.saveEmployee()
```

The internal call uses `this`, which references the actual target object.

It doesn't go back through the CGLIB proxy.

Therefore, the `@Transactional` interceptor is bypassed for `saveEmployee()`.

**Solution**: Move the transactional method into another Spring-managed service and invoke it through that service's injected proxy.

For example:

```
@Service
public class EmployeeService {

    private final EmployeeTransactionService transactionService;

    public EmployeeService(
            EmployeeTransactionService transactionService) {
        this.transactionService = transactionService;
    }

    public void processEmployee() {
        transactionService.saveEmployee();
    }
}
```

```
@Service
public class EmployeeTransactionService {

    @Transactional
    public void saveEmployee() {
        System.out.println("Saving employee");
    }
}
```

Now the call goes through the transactional proxy.

---

### Explained in detail how transactional interceptor bypassed?

**Forget Spring and CGLIB for a moment. First, understand normal Java `this`**

```
public class EmployeeService {

    public void processEmployee() {
        saveEmployee();
    }

    public void saveEmployee() {
        System.out.println("Saving employee");
    }
}
```

When you execute:

```
EmployeeService service = new EmployeeService();
service.processEmployee();
```

Inside `processEmployee()`, Java effectively executes:

```
this.saveEmployee();
```

Here, `this` refers to the current object, which is the `EmployeeService` instance.

There is nothing special about Spring here. This is normal Java behavior.

**Now comes, Spring and CGLIB for a moment**
```
@Service
public class EmployeeService {

    public void processEmployee() {

        saveEmployee();
    }

    @Transactional
    public void saveEmployee() {
        System.out.println("Saving employee");
    }
}
```

And the controller:
```
@RestController
public class EmployeeController {

    private final EmployeeService employeeService;

    public EmployeeController(EmployeeService employeeService) {
        this.employeeService = employeeService;
    }

    public void execute() {
        employeeService.processEmployee();
    }
}
```

When Spring starts the application, approximately these things happen:

**Step 1**: Spring creates the original `EmployeeService` object.
```
EmployeeService target = new EmployeeService();
```

**Step 2**: Spring sees `@Transactional` on `saveEmployee()`.

It determines that this bean needs transactional proxying.

**Step 3**: Spring creates a CGLIB proxy around the original object.

Conceptually:

```
EmployeeService proxy =
    createCglibProxy(target);
```

**Step 4**: Spring registers the proxy as the bean that other components should receive.

**Step 5**: Spring injects that proxy into the controller.

```
this.employeeService = proxy;
```

This is the important part!

The controller does not normally receive the raw target object. It receives the proxy.

**Now what happens when the controller calls processEmployee()**

```
employeeService.processEmployee();
```

Remember:

```
employeeService = proxy;
```

Therefore, the actual call is:

```
proxy.processEmployee();
```

The proxy delegates execution to the target:

```
target.processEmployee();
```

Inside the target:

```
public void processEmployee() {

    saveEmployee();
}
```

Java effectively executes:

```
this.saveEmployee();
```

Here, `this` refers to the target object.

So the call becomes:

```
target.saveEmployee();
```

It doesn't go through the proxy again.

---

### Explain in detail how call goes through the transactional proxy after transactional method into another Spring-managed service

Consider these 3 classes:

**EmployeeController.java**

```
@RestController
public class EmployeeController {

    private final EmployeeService employeeService;

    public EmployeeController(EmployeeService employeeService) {
        this.employeeService = employeeService;
    }

    public void execute() {
        employeeService.processEmployee();
    }
}
```

**EmployeeService.java**

```
@Service
public class EmployeeService {

    private final EmployeeTransactionService transactionService;

    public EmployeeService(
            EmployeeTransactionService transactionService) {
        this.transactionService = transactionService;
    }

    public void processEmployee() {

        System.out.println("Processing employee");

        transactionService.saveEmployee();
    }
}
```

**EmployeeTransactionService.java**

```
@Service
public class EmployeeTransactionService {

    @Transactional
    public void saveEmployee() {

        System.out.println("Saving employee");

        // Database operations
    }
}
```

Notice that we have two different classes.

- EmployeeService calls EmployeeTransactionService.
- saveEmployee() is annotated with @Transactional.

When Spring starts, it creates these objects:

- EmployeeService (Original bean)
- EmployeeTransactionService CGLIB Proxy (Injected into EmployeeService)
- EmployeeTransactionService Target (Contains the actual saveEmployee() implementation)

The important thing is:
```
this.transactionService = proxy;
```

Spring injects the proxy into `EmployeeService`, not the raw target object.

**Spring @Transactional – Proxy Execution Flow**

**Execution Flow:**

```
Controller
    |
    | employeeService.processEmployee() 
    v
EmployeeService
    |
    | processEmployee()
    |
    | transactionService.saveEmployee() 
    | (Different object reference)
    v
EmployeeTransactionService Proxy
    |
    | saveEmployee()
    v
TransactionInterceptor
    |
    | Begin / Join Transaction
    v
EmployeeTransactionService Target
    |
    | Executes actual saveEmployee()
    v
TransactionInterceptor
    |
    | Commit / Rollback
    v
Controller receives result
```

**Explanation**

1. **Controller:** Calls `employeeService.processEmployee()`.
2. **EmployeeService:** Executes `processEmployee()` and calls `transactionService.saveEmployee()`. TransactionService is proxy. saveEmployee method annotated with transaction called on proxy obj.
3. **EmployeeTransactionService Proxy:** Receives the call because Spring injected the proxy reference.
4. **TransactionInterceptor:** Intercepts the call and begins or joins a transaction.
5. **EmployeeTransactionService Target:** Executes the actual `saveEmployee()` implementation.
6. **TransactionInterceptor:** Commits or rolls back the transaction based on the execution result.

The call goes through the transactional proxy because `transactionService` references the Spring-managed proxy, not the raw target object.

**Proxy → TransactionInterceptor → Target**

---

### The actual difference:

**Self-invocation**

**Proxy → Target → Target**

**Indetail**:

proxy.processEmployee()

proxy delegates to target 

actual.processEmployee()

actual.saveEmployee()    // saveEmployee() is called directly on the actual object not proxy.


**Different Spring-managed service**

**Proxy → Interceptor → Target**

**indetail:**

actual.processEmployee() 
 
proxy.saveEmployee()     

proxy delegates to target 

actual.saveEmployee()      // saveEmployee() enters its proxy before reaching the actual object above.

**Imp observation:**

The proxy delegates execution to the target in BOTH cases

The difference is **whether the method call enters the proxy before reaching the target / actual**



