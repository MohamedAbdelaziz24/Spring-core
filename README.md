# Spring Core: IoC and Dependency Injection (DI)

A detailed guide to the heart of the Spring Framework: the **IoC container** and **Dependency Injection**, with Java examples.

## Table of Contents

1. [The problem Spring solves](#1-the-problem-spring-solves)
2. [IoC (Inversion of Control)](#2-ioc-inversion-of-control)
3. [DI (Dependency Injection)](#3-di-dependency-injection)
4. [The Spring IoC container](#4-the-spring-ioc-container)
5. [Setting up a project](#5-setting-up-a-project)
6. [Defining beans](#6-defining-beans)
7. [Types of dependency injection](#7-types-of-dependency-injection)
8. [Resolving ambiguity](#8-resolving-ambiguity-autowired-qualifier-primary)
9. [Injecting values and properties](#9-injecting-values-and-properties)
10. [Bean scopes](#10-bean-scopes)
11. [Bean lifecycle](#11-bean-lifecycle)
12. [Lazy initialization](#12-lazy-initialization)
13. [Circular dependencies](#13-circular-dependencies)
14. [Profiles](#14-profiles)
15. [Testing benefits](#15-testing-benefits)
16. [Best practices](#16-best-practices)
17. [Quick reference](#17-quick-reference)

---

## 1. The problem Spring solves

Imagine an `OrderService` that needs a `PaymentService`. Without a framework, the class creates its own dependency:

```java
class OrderService {
    // OrderService decides WHICH payment class to use and HOW to build it
    private final CreditCardPayment payment = new CreditCardPayment();

    public void checkout(double amount) {
        payment.pay(amount);
    }
}
```

Problems with this approach:

- **Tight coupling:** `OrderService` is hard-wired to `CreditCardPayment`. Switching to PayPal means editing `OrderService`.
- **Hard to test:** you cannot replace the payment with a fake (mock) in unit tests.
- **Hard to configure:** if `CreditCardPayment` needs its own dependencies, `OrderService` must know how to build them all.
- **Object lifecycle is manual:** you decide when objects are created, shared, or destroyed.

Spring solves this by taking over the creation and wiring of objects.

---

## 2. IoC (Inversion of Control)

**Inversion of Control** is a design principle: instead of your code controlling the creation and management of its dependencies, **control is handed to an external framework (the container)**.

| | Traditional control | Inversion of Control |
|---|---|---|
| Who creates objects? | Your code (`new`) | The container |
| Who wires dependencies? | Your code | The container |
| Who manages lifecycle? | Your code | The container |
| Your code's role | Drives everything | Declares what it needs |

> **The Hollywood Principle:** "Don't call us, we'll call you." You don't go and fetch your dependencies; the container delivers them to you.

IoC is the **principle**. Dependency Injection is the most common **technique** used to implement it. (Another is the Service Locator pattern, which Spring supports through `ApplicationContext.getBean()` but which is discouraged in application code.)

---

## 3. DI (Dependency Injection)

**Dependency Injection** is a pattern where an object receives the other objects it depends on from the outside, instead of creating them itself.

### DI without Spring (manual DI)

```java
interface PaymentService {
    void pay(double amount);
}

class CreditCardPayment implements PaymentService {
    public void pay(double amount) {
        System.out.println("Paid " + amount + " by credit card");
    }
}

class PayPalPayment implements PaymentService {
    public void pay(double amount) {
        System.out.println("Paid " + amount + " via PayPal");
    }
}

class OrderService {
    private final PaymentService payment;

    // The dependency is INJECTED through the constructor
    OrderService(PaymentService payment) {
        this.payment = payment;
    }

    public void checkout(double amount) {
        payment.pay(amount);
    }
}

public class ManualDiDemo {
    public static void main(String[] args) {
        // YOU wire things together in main()
        PaymentService payment = new PayPalPayment();
        OrderService service = new OrderService(payment);
        service.checkout(100);
    }
}
```

This is already DI. `OrderService` depends only on the `PaymentService` **interface** and does not know which implementation it gets.

The downside: in a large application, you would write hundreds of lines of wiring code by hand in `main()`. **Spring automates exactly this wiring.**

### DI with Spring

You declare the classes and what they need. Spring creates and connects them:

```java
@Service
class PayPalPayment implements PaymentService { /* ... */ }

@Service
class OrderService {
    private final PaymentService payment;

    OrderService(PaymentService payment) {   // Spring injects it
        this.payment = payment;
    }
}
```

---

## 4. The Spring IoC container

The **IoC container** is the part of Spring that:

1. Reads your configuration (what beans exist and how they relate).
2. Creates the objects (**beans**).
3. Injects dependencies into them.
4. Manages their lifecycle until the application shuts down.

A **bean** is simply an object that is created, assembled, and managed by the Spring container.

### Container interfaces

| Interface | Description |
|---|---|
| `BeanFactory` | The basic container. Provides core DI. Lazily instantiates beans. Rarely used directly. |
| `ApplicationContext` | Extends `BeanFactory`. Adds event publishing, internationalization (i18n), resource loading, AOP integration, and eager singleton creation. **This is what you normally use.** |

### Common `ApplicationContext` implementations

| Class | Configuration source |
|---|---|
| `AnnotationConfigApplicationContext` | Java classes annotated with `@Configuration` / `@Component` |
| `ClassPathXmlApplicationContext` | XML file on the classpath |
| `FileSystemXmlApplicationContext` | XML file on the file system |

### How the container works (simplified)

```
Configuration metadata          Your classes (POJOs)
 (annotations / Java / XML)            |
          \                            |
           v                           v
        +---------------------------------+
        |        Spring IoC Container     |
        |  1. read bean definitions       |
        |  2. instantiate beans           |
        |  3. inject dependencies         |
        |  4. call lifecycle callbacks    |
        +---------------------------------+
                        |
                        v
            Fully configured, ready-to-use
                 application (beans)
```

---

## 5. Setting up a project

### Maven

```xml
<dependencies>
    <!-- spring-context transitively brings spring-core, spring-beans, spring-aop, spring-expression -->
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>${spring.version}</version>
    </dependency>

    <!-- Needed for @PostConstruct / @PreDestroy on Spring 6 (Jakarta namespace) -->
    <dependency>
        <groupId>jakarta.annotation</groupId>
        <artifactId>jakarta.annotation-api</artifactId>
        <version>2.1.1</version>
    </dependency>
</dependencies>
```

Use a current Spring Framework 6.x version for `${spring.version}`. Spring 6 requires **Java 17 or later**.

### Suggested package layout

```
com.example.app
├── AppConfig.java
├── Main.java
├── payment
│   ├── PaymentService.java
│   ├── CreditCardPayment.java
│   └── PayPalPayment.java
└── order
    └── OrderService.java
```

---

## 6. Defining beans

There are three ways to tell Spring about your beans.

### 6.1 Stereotype annotations + component scanning

Mark your classes, then tell Spring where to scan:

| Annotation | Typical use |
|---|---|
| `@Component` | Generic Spring-managed component |
| `@Service` | Business logic layer |
| `@Repository` | Data access layer (also translates persistence exceptions) |
| `@Controller` / `@RestController` | Web layer |

```java
package com.example.app.payment;

import org.springframework.stereotype.Service;

@Service
public class CreditCardPayment implements PaymentService {
    @Override
    public void pay(double amount) {
        System.out.println("Paid " + amount + " by credit card");
    }
}
```

```java
package com.example.app;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan("com.example.app")   // scan this package and its sub-packages
public class AppConfig { }
```

```java
package com.example.app;

import com.example.app.order.OrderService;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Main {
    public static void main(String[] args) {
        // try-with-resources closes the context, triggering @PreDestroy callbacks
        try (var context = new AnnotationConfigApplicationContext(AppConfig.class)) {
            OrderService service = context.getBean(OrderService.class);
            service.checkout(100);
        }
    }
}
```

### 6.2 Java-based configuration (`@Configuration` + `@Bean`)

Use this when you cannot annotate the class (third-party libraries) or want explicit control:

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class AppConfig {

    @Bean
    public PaymentService paymentService() {
        return new PayPalPayment();
    }

    @Bean
    public OrderService orderService(PaymentService paymentService) {
        // Spring passes the paymentService bean as an argument
        return new OrderService(paymentService);
    }
}
```

The bean name defaults to the method name (`paymentService`, `orderService`).

### 6.3 XML configuration (legacy)

```xml
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans
                           http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="paymentService" class="com.example.app.payment.PayPalPayment"/>

    <bean id="orderService" class="com.example.app.order.OrderService">
        <constructor-arg ref="paymentService"/>
    </bean>
</beans>
```

```java
var context = new ClassPathXmlApplicationContext("beans.xml");
```

XML is still found in older projects, but new code almost always uses annotations and Java config.

---

## 7. Types of dependency injection

### 7.1 Constructor injection (recommended)

```java
@Service
public class OrderService {

    private final PaymentService payment;
    private final NotificationService notification;

    // Since Spring 4.3, @Autowired is optional when a class has ONE constructor
    public OrderService(PaymentService payment, NotificationService notification) {
        this.payment = payment;
        this.notification = notification;
    }

    public void checkout(double amount) {
        payment.pay(amount);
        notification.send("Order confirmed: " + amount);
    }
}
```

Why it is preferred:

- Dependencies can be `final`, so the object is **immutable** and always fully initialized.
- Required dependencies are explicit: you cannot create the object without them.
- Easy to unit test with plain `new OrderService(mockPayment, mockNotification)`, with no Spring needed.
- Makes it obvious when a class has too many dependencies (a design smell).

### 7.2 Setter injection

```java
@Service
public class ReportService {

    private FormatterService formatter;

    @Autowired
    public void setFormatter(FormatterService formatter) {
        this.formatter = formatter;
    }
}
```

Use it for **optional** dependencies or ones that may be re-configured after creation. The field cannot be `final`, and the object can briefly exist without its dependency.

### 7.3 Field injection (avoid in production code)

```java
@Service
public class UserService {

    @Autowired
    private UserRepository repository;   // injected via reflection
}
```

It looks concise, but:

- The field cannot be `final`.
- It hides dependencies, so the class can silently grow too many of them.
- It cannot be instantiated in a plain unit test without reflection or Spring.
- It couples your class to the Spring container.

### Comparison

| | Constructor | Setter | Field |
|---|---|---|---|
| Immutable (`final`) fields | Yes | No | No |
| Good for required dependencies | Yes | No | No |
| Good for optional dependencies | Possible | Yes | Possible |
| Easy to unit test without Spring | Yes | Yes | No |
| Detects circular dependencies early | Yes | No | No |
| Recommended | **Yes** | Sometimes | Avoid |

---

## 8. Resolving ambiguity: `@Autowired`, `@Qualifier`, `@Primary`

By default Spring injects **by type**. If two beans match the same type, Spring cannot decide and throws `NoUniqueBeanDefinitionException`.

```java
@Service
class CreditCardPayment implements PaymentService { /* ... */ }

@Service
class PayPalPayment implements PaymentService { /* ... */ }

@Service
class OrderService {
    OrderService(PaymentService payment) { }   // ERROR: two candidates
}
```

### Fix 1: `@Primary` (a default choice)

```java
@Service
@Primary
class CreditCardPayment implements PaymentService { /* ... */ }
```

### Fix 2: `@Qualifier` (choose by name)

```java
@Service("paypal")
class PayPalPayment implements PaymentService { /* ... */ }

@Service
class OrderService {
    private final PaymentService payment;

    OrderService(@Qualifier("paypal") PaymentService payment) {
        this.payment = payment;
    }
}
```

### Fix 3: match the parameter name to the bean name

If compiled with the `-parameters` flag, Spring can fall back to matching the constructor parameter name (e.g. `payPalPayment`) with a bean name. This is fragile, so prefer `@Qualifier`.

### Injecting all implementations

```java
@Service
class PaymentRouter {
    private final List<PaymentService> allPayments;      // every PaymentService bean
    private final Map<String, PaymentService> byName;    // bean name -> bean

    PaymentRouter(List<PaymentService> allPayments, Map<String, PaymentService> byName) {
        this.allPayments = allPayments;
        this.byName = byName;
    }
}
```

### Optional dependencies

```java
OrderService(Optional<DiscountService> discount) { }    // empty if no bean exists
// or
@Autowired(required = false)
public void setDiscount(DiscountService discount) { }
```

---

## 9. Injecting values and properties

Use `@Value` and `@PropertySource` for configuration values.

`src/main/resources/app.properties`:

```properties
app.name=My Shop
app.tax-rate=0.14
app.support-email=support@example.com
```

```java
@Configuration
@PropertySource("classpath:app.properties")
public class AppConfig { }
```

```java
@Service
public class PricingService {

    private final double taxRate;
    private final String appName;

    public PricingService(@Value("${app.tax-rate}") double taxRate,
                          @Value("${app.name:Default Shop}") String appName) {  // default after ':'
        this.taxRate = taxRate;
        this.appName = appName;
    }

    public double withTax(double price) {
        return price * (1 + taxRate);
    }
}
```

For grouped settings, Spring Boot's `@ConfigurationProperties` is a cleaner alternative.

---

## 10. Bean scopes

A **scope** defines how many instances of a bean exist and how long they live.

| Scope | Meaning | Default? |
|---|---|---|
| `singleton` | One shared instance per container | **Yes** |
| `prototype` | A new instance every time the bean is requested | |
| `request` | One per HTTP request (web apps only) | |
| `session` | One per HTTP session (web apps only) | |
| `application` | One per `ServletContext` (web apps only) | |
| `websocket` | One per WebSocket session (web apps only) | |

```java
@Component
@Scope("prototype")
public class ShoppingCart { }
```

or, with Java config:

```java
@Bean
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
public ShoppingCart shoppingCart() {
    return new ShoppingCart();
}
```

Demonstration:

```java
try (var ctx = new AnnotationConfigApplicationContext(AppConfig.class)) {
    PaymentService a = ctx.getBean(PaymentService.class);
    PaymentService b = ctx.getBean(PaymentService.class);
    System.out.println(a == b);   // true for singleton, false for prototype
}
```

Important notes:

- **Singleton does not mean the GoF Singleton pattern.** It means one instance per container, and Spring manages it. Singleton beans should be **stateless** (or thread-safe), because many threads share them.
- Injecting a **prototype into a singleton** gives you only one prototype instance (created at injection time). To get a fresh one each time, inject an `ObjectProvider<ShoppingCart>` and call `getObject()`, or use a scoped proxy.

---

## 11. Bean lifecycle

Spring controls the whole life of a singleton bean.

```
1. Instantiate the bean               (constructor is called)
2. Populate dependencies              (setter / field injection)
3. Aware callbacks                    (BeanNameAware, ApplicationContextAware, ...)
4. BeanPostProcessor.postProcessBeforeInitialization
5. @PostConstruct
6. InitializingBean.afterPropertiesSet()
7. Custom init-method (@Bean(initMethod = "..."))
8. BeanPostProcessor.postProcessAfterInitialization   <-- proxies (AOP, @Transactional) created here
        ... bean is READY and in use ...
9. @PreDestroy
10. DisposableBean.destroy()
11. Custom destroy-method (@Bean(destroyMethod = "..."))
```

### Example with callbacks

```java
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import org.springframework.stereotype.Component;

@Component
public class CacheManager {

    public CacheManager() {
        System.out.println("1. Constructor");
    }

    @PostConstruct
    public void init() {
        System.out.println("2. @PostConstruct: warming up the cache");
    }

    public void use() {
        System.out.println("3. Bean in use");
    }

    @PreDestroy
    public void cleanup() {
        System.out.println("4. @PreDestroy: flushing and clearing the cache");
    }
}
```

```java
public class LifecycleDemo {
    public static void main(String[] args) {
        try (var ctx = new AnnotationConfigApplicationContext(AppConfig.class)) {
            ctx.getBean(CacheManager.class).use();
        }   // closing the context triggers @PreDestroy
    }
}
```

Output:

```
1. Constructor
2. @PostConstruct: warming up the cache
3. Bean in use
4. @PreDestroy: flushing and clearing the cache
```

### Bean post processors

A `BeanPostProcessor` lets you hook into the creation of **every** bean. Spring itself uses them to implement `@Autowired`, `@Transactional`, AOP proxies, and more.

```java
@Component
public class LoggingBeanPostProcessor implements BeanPostProcessor {

    @Override
    public Object postProcessAfterInitialization(Object bean, String beanName) {
        System.out.println("Bean ready: " + beanName);
        return bean;
    }
}
```

Note: prototype beans are created and handed to you, but Spring does **not** call their destroy callbacks. Cleaning them up is your responsibility.

---

## 12. Lazy initialization

By default, singleton beans are created **eagerly** at startup. This surfaces configuration errors immediately. Use `@Lazy` to delay creation until first use:

```java
@Component
@Lazy
public class HeavyReportGenerator { }
```

or inject a lazy proxy:

```java
public OrderService(@Lazy HeavyReportGenerator generator) { }
```

---

## 13. Circular dependencies

A circular dependency happens when A needs B and B needs A:

```java
@Service
class A {
    A(B b) { }
}

@Service
class B {
    B(A a) { }
}
```

With constructor injection, Spring cannot create either one first and fails with `BeanCurrentlyInCreationException`. (Spring Boot also disallows circular references by default.)

Ways to fix it, in order of preference:

1. **Redesign.** A cycle usually means responsibilities are mixed. Extract the shared logic into a third class `C` that both `A` and `B` depend on.
2. **Use events** (`ApplicationEventPublisher`) so one side does not call the other directly.
3. **Break the cycle with `@Lazy`** on one of the injection points:

```java
@Service
class A {
    A(@Lazy B b) { }
}
```

4. **Use setter injection** for one side. This is a last resort, because it hides the design problem.

---

## 14. Profiles

Profiles let you register different beans for different environments.

```java
@Configuration
public class PaymentConfig {

    @Bean
    @Profile("dev")
    public PaymentService fakePayment() {
        return amount -> System.out.println("[DEV] Pretend paid " + amount);
    }

    @Bean
    @Profile("prod")
    public PaymentService realPayment() {
        return new PayPalPayment();
    }
}
```

Activate a profile:

```java
var ctx = new AnnotationConfigApplicationContext();
ctx.getEnvironment().setActiveProfiles("dev");
ctx.register(PaymentConfig.class, OrderService.class);
ctx.refresh();
```

or with a JVM argument: `-Dspring.profiles.active=dev`.

---

## 15. Testing benefits

DI is a major reason Spring code is easy to test.

### Plain unit test (no Spring)

```java
class OrderServiceTest {

    @Test
    void checkoutChargesThePayment() {
        // A hand-written fake implementation
        List<Double> paid = new ArrayList<>();
        PaymentService fakePayment = paid::add;

        OrderService service = new OrderService(fakePayment);
        service.checkout(50);

        assertEquals(List.of(50.0), paid);
    }
}
```

This works only because of constructor injection. There is no container, no reflection, and the test runs in milliseconds.

### Integration test with the container

```java
@SpringJUnitConfig(AppConfig.class)
class OrderServiceIntegrationTest {

    @Autowired
    OrderService orderService;

    @Test
    void contextWiresEverything() {
        assertNotNull(orderService);
    }
}
```

---

## 16. Best practices

- **Prefer constructor injection** for required dependencies, and make the fields `final`.
- **Program to interfaces.** Depend on `PaymentService`, not `PayPalPayment`.
- **Avoid field injection** in production code.
- **Keep singleton beans stateless**, or make their state thread-safe.
- **Do not call `getBean()` in business code.** That is the Service Locator anti-pattern. Ask for dependencies through injection. Use `getBean()` only at the application entry point.
- **Avoid circular dependencies.** Treat them as a design smell.
- **Too many constructor parameters** (more than about 4 or 5) usually means the class does too much. Split it.
- **Use `@Qualifier` / `@Primary`** deliberately to resolve ambiguity instead of relying on parameter names.
- **Externalize configuration** with properties and profiles instead of hard-coding values.
- **Close the context** (try-with-resources) so destroy callbacks run.

---

## 17. Quick reference

| Concept / annotation | Purpose |
|---|---|
| IoC | The container controls object creation and wiring |
| DI | Dependencies are supplied from outside, not created inside |
| `ApplicationContext` | The main Spring container |
| Bean | An object managed by the container |
| `@Component`, `@Service`, `@Repository`, `@Controller` | Mark classes as beans |
| `@Configuration` | Class that defines beans |
| `@Bean` | Method whose return value is a bean |
| `@ComponentScan` | Where to look for annotated classes |
| `@Autowired` | Request injection (optional on a single constructor) |
| `@Qualifier("name")` | Pick a bean by name |
| `@Primary` | Default bean when several match |
| `@Value("${key}")` | Inject a property or literal |
| `@PropertySource` | Load a properties file |
| `@Scope` | Set the bean scope |
| `@Lazy` | Delay creation until first use |
| `@Profile` | Register a bean only in certain environments |
| `@PostConstruct` / `@PreDestroy` | Lifecycle callbacks |

---

## Further reading

- [Spring Framework Reference: The IoC Container](https://docs.spring.io/spring-framework/reference/core/beans.html)
- [Spring Framework API documentation](https://docs.spring.io/spring-framework/docs/current/javadoc-api/)
- Martin Fowler, ["Inversion of Control Containers and the Dependency Injection pattern"](https://martinfowler.com/articles/injection.html)
