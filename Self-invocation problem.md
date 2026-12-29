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

Consider:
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

Your controller receives the proxy, not the original target object directly.

**What happens when the controller calls processEmployee()?**

Let's follow the execution.

**Step 1: Controller calls the proxy**
```
employeeService.processEmployee();
```

The controller's `employeeService` reference points to the CGLIB proxy.

**Step 2: Proxy intercepts the call**

The proxy delegates `processEmployee()` to the original target object.

Conceptually:
```
target.processEmployee();
```

