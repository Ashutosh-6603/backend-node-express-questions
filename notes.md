## NODE JS QUESTIONS

# Explain the event-driven architecture of Node.js.

- Event-driven architecture

        - Single thread + event loop: JS runs on a single thread. I/O (fs, net, DNS, etc.) is offloaded to libuv (thread pool / OS), and results are queued back. The event loop pulls callbacks off queues and executes them.

        - Queues/phases (simplified): timers → pending callbacks → idle/prepare → poll (I/O) → check (setImmediate) → close callbacks. Microtasks (Promises, process.nextTick) run between ticks and after each callback.

        - Why it scales: since I/O is async, you don’t block the thread waiting on disk/network.

# What are streams in Node.js?

- Streams in Node

  - Types: Readable (data source), Writable (data sink), Duplex (both), Transform (both + modify).

  - Benefits: process data incrementally (constant memory), backpressure built-in.

  - Example: pipe a file through gzip to response.

# Difference between process.nextTick() and setImmediate().

- process.nextTick() vs setImmediate()

        - process.nextTick: microtask; runs before the event loop continues, i.e., before I/O and timers. Overuse can starve the loop.

        - setImmediate: macrotask scheduled for the check phase; runs after the poll phase (I/O callbacks).

        - Rule of thumb: use nextTick for tiny, immediate follow-ups (e.g., erroring on constructor); setImmediate to allow I/O to proceed and avoid starvation.

# How to handle uncaught exceptions and unhandled promise rejections in Node?

- In Node.js, there are two common types of runtime errors you need to handle carefully in production-level applications:

        - Uncaught Exceptions → Errors that are not caught by try...catch in synchronous code.

        - Unhandled Promise Rejections → Errors that occur in Promises but aren't handled using .catch() or try...catch in async/await.

- Best Practices for Production 🏆

| **Best Practice**                         | **Why**                                                         |
| ----------------------------------------- | --------------------------------------------------------------- |
| **Always log errors**                     | Helps debug issues later                                        |
| **Use a logging library**                 | Use **Winston** or **Pino** for structured logs                 |
| **Gracefully shut down servers**          | Avoids leaving open connections                                 |
| **Monitor crashes**                       | Use **PM2**, **Docker health checks**, or **Kubernetes probes** |
| **Use domains or async hooks cautiously** | Can isolate failing requests but adds complexity                |
| **Handle async/await with try...catch**   | Prevents most unhandled rejections                              |

- Summary

| **Scenario**              | **Event to Use**                   | **Action**              |
| ------------------------- | ---------------------------------- | ----------------------- |
| Synchronous error         | `process.on("uncaughtException")`  | Log → Exit              |
| Async Promise rejection   | `process.on("unhandledRejection")` | Log → Graceful shutdown |
| Async/Await inside routes | `try...catch` or `.catch()`        | Handle locally          |
| Production logging        | Use Winston / Pino                 | Better tracking         |

# Explain cluster module in Node.js.

1. What is the Cluster Module in Node.js?

- Node.js runs on a single thread by default, meaning it can only use one CPU core at a time.

- If your machine has 4 or 8 cores, Node.js doesn't utilize them automatically.

- The Cluster module helps us create multiple worker processes (child processes) that share the same server port and can handle requests in parallel.

2. Why Do We Need Clustering? 🔑

- Without Clustering

  - Node.js uses single-threaded event loop.

  - If your app is CPU-intensive (e.g., image processing, encryption, compression), the event loop blocks, slowing performance.

  - You cannot utilize all CPU cores effectively.

- With Clustering

  - You can spawn multiple processes (one per CPU core).

  - Load is distributed among workers.

  - Achieves true parallelism for CPU-bound tasks.

```
// cluster-demo.js
const cluster = require("cluster");
const http = require("http");
const os = require("os");

if (cluster.isMaster) {
  console.log(`👑 Master process started: ${process.pid}`);

  const numCPUs = os.cpus().length;

  // Fork workers equal to number of CPU cores
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }

  // Listen for worker exit and restart automatically
  cluster.on("exit", (worker) => {
    console.log(`❌ Worker ${worker.process.pid} died. Restarting...`);
    cluster.fork();
  });

} else {
  // Workers can share the same TCP connection
  const server = http.createServer((req, res) => {
    res.writeHead(200);
    res.end(`Handled by worker: ${process.pid}`);
  });

  server.listen(3000, () => {
    console.log(`🚀 Worker ${process.pid} started`);
  });
}
```

=> How It Works

- Master process (cluster.isMaster) → creates worker processes.

- Worker processes (cluster.isWorker) → actually run the HTTP server.

- Requests are automatically load-balanced by the OS kernel, not Node.js.

3. When to Use Cluster Module ✅

| **Use Case**                        | **Cluster Recommended?** | **Reason**                                     |
| ----------------------------------- | ------------------------ | ---------------------------------------------- |
| **CPU-bound tasks**                 | ✅ Yes                   | Can distribute heavy computations across cores |
| **High traffic APIs**               | ✅ Yes                   | Improves request handling capacity             |
| **File uploads & image processing** | ✅ Yes                   | Uses parallel workers                          |
| **Low traffic apps**                | ❌ No                    | Unnecessary overhead                           |
| **Serverless environments**         | ❌ No                    | Managed scaling, cluster not needed            |

4. Cluster vs Child Processes ⚡

| **Feature**    | **Cluster Module**               | **Child Process Module**    |
| -------------- | -------------------------------- | --------------------------- |
| Purpose        | Scaling servers across CPU cores | Running independent scripts |
| Port Sharing   | ✅ Yes                           | ❌ No                       |
| Communication  | Built-in IPC                     | Manual messaging            |
| Load Balancing | Automatic                        | Manual                      |
| Use Case       | Web servers                      | Background workers          |

8.  Best Practices for Production 🏆
    a) Use PM2 Instead of Native Cluster

         - PM2 is a process manager for Node.js.

         - Handles clustering, automatic restarts, zero-downtime deployments.

```
npm install -g pm2
pm2 start server.js -i max

```

This automatically uses all CPU cores.

b) Graceful Shutdown

```
process.on("SIGTERM", () => {
  server.close(() => {
    console.log("🔻 Worker shutting down...");
    process.exit(0);
  });
});
```

c) Monitor Workers

```
cluster.on("online", (worker) => {
  console.log(`✅ Worker ${worker.process.pid} is online`);
});

```

## EXPRESS JS QUESTIONS

# How does middleware work in Express.js?

1. What is Middleware in Express.js?

- Middleware in Express.js are functions that sit between the request and response cycle.
  They intercept incoming requests and can:

        - Execute code

        - Modify the req and res objects

        - End the request-response cycle

        - Pass control to the next middleware using next()

Think of them as layers between the client and server.

2. How Middleware Works ⚡

Request Lifecycle:

        - Client sends request → req

        - Middleware processes request (logging, authentication, validation, etc.)

        - Passes control to the next middleware/route handler using next()

        - Server sends back the res to client

3. Types of Middleware in Express.js 🔑

A) Application-Level Middleware
B) Router-Level Middleware
C) Built-in Middleware
D) Third-Party Middleware
E) Error-Handling Middleware

4. When to Use Middleware ✅

| **Middleware Type** | **Use Case**                     |
| ------------------- | -------------------------------- |
| Logging             | Request logs, e.g. **morgan**    |
| Authentication      | JWT, OAuth, Sessions             |
| Validation          | Validate request body & params   |
| Error Handling      | Catch & handle errors gracefully |
| Security            | Use **helmet**, **rate-limiter** |
| Performance         | Compression, caching             |
| Static Files        | Serve images, CSS, JS            |

5. Production Best Practices 🏆

✅ Use modular middlewares → keep them in a separate middlewares/ folder.

✅ Always have a global error-handling middleware.

✅ Use async handlers for promises.

✅ Use helmet and cors for security.

✅ Keep logging middleware at the top.

✅ Put error-handling middleware at the bottom.

6. Summary

| **Concept**    | **Description**                                                |
| -------------- | -------------------------------------------------------------- |
| Middleware     | Functions between request & response                           |
| Types          | App-level, Router-level, Built-in, Third-party, Error-handling |
| `next()`       | Passes control to next middleware                              |
| Error Handling | Uses `next(err)` or try-catch                                  |
| Best Practice  | Keep middlewares modular & ordered                             |

# Difference between app.use() and app.all().

- Both app.use() and app.all() are used to handle incoming requests in Express.js, but they behave very differently.

| **Aspect**          | **`app.use()`** 🟢                           | **`app.all()`** 🔵                                     |
| ------------------- | -------------------------------------------- | ------------------------------------------------------ |
| **Purpose**         | Mounts **middleware functions**              | Handles **all HTTP methods** for a specific route      |
| **Methods Covered** | All HTTP methods (GET, POST, PUT, etc.)      | All HTTP methods (GET, POST, PUT, etc.)                |
| **Path Matching**   | **Prefix-based matching**                    | **Exact path matching**                                |
| **Common Use**      | Global or route-specific middleware          | Handling all requests for a route                      |
| **Calls `next()`?** | ✅ Usually passes control to next middleware | ❌ Ends request-response cycle unless `next()` is used |
| **Typical Usage**   | Logging, authentication, parsing             | Fallback routes, API catch-alls                        |

| **Feature**          | **`app.use()`** 🟢                   | **`app.all()`** 🔵                  |
| -------------------- | ------------------------------------ | ----------------------------------- |
| **Primary Purpose**  | Middleware registration              | Handle all HTTP methods for a route |
| **Path Matching**    | **Prefix-based**                     | **Exact match**                     |
| **HTTP Methods**     | All methods                          | All methods                         |
| **Common Use**       | Logging, auth, parsing, static files | Fallback routes, API endpoints      |
| **Calls `next()`?**  | ✅ Usually                           | ❌ Usually ends request             |
| **Wildcard Support** | ✅ Yes                               | ✅ Yes                              |

# How to serve static files in Express?

- Use the built-in middleware express.static().

- Place static files in a dedicated public/ folder.

- Mount it using app.use(express.static("public")).

- For production, prefer absolute paths and enable caching.

## NEST JS QUESTIONS

# Difference between controllers, providers, and modules in Nest.js.

- In Nest.js, an application is built around three main building blocks:

| **Concept**     | **Purpose**                                                               | **Scope**             |
| --------------- | ------------------------------------------------------------------------- | --------------------- |
| **Controllers** | Handle **incoming requests** and return **responses**                     | API layer             |
| **Providers**   | Contain **business logic**, reusable services, database access, etc.      | Service layer         |
| **Modules**     | Organize the app into **logical units** and group controllers + providers | Application structure |

- How They Work Together

Flow:

1. Controller → Receives request.

2. Provider/Service → Handles business logic.

3. Module → Organizes and connects them.

Example: GET /users

- Request comes to UsersController.

- Controller calls UsersService.findAll().

- Service fetches data and returns it.

- Controller sends response to client.

| **Aspect**               | **Controllers** 🎮               | **Providers** 🧩                            | **Modules** 📦                        |
| ------------------------ | -------------------------------- | ------------------------------------------- | ------------------------------------- |
| **Purpose**              | Handle HTTP requests & responses | Contain business logic & reusable functions | Group related controllers & providers |
| **Decorator**            | `@Controller()`                  | `@Injectable()`                             | `@Module()`                           |
| **Scope**                | API layer                        | Service layer                               | Organizational layer                  |
| **Dependency Injection** | Inject services/providers        | Inject other services/providers             | Imports/exports modules               |
| **Example**              | `users.controller.ts`            | `users.service.ts`                          | `users.module.ts`                     |

# How dependency injection works in Nest.js?

1. What is Dependency Injection (DI)?

Dependency Injection is a design pattern where a class does not create its own dependencies.
Instead, dependencies are provided (injected) by an external container — in Nest.js, this is the IoC (Inversion of Control) container.

```
@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {} // ✅ Injected automatically

  @Get()
  getUsers() {
    return this.usersService.findAll();
  }
}
```

- We don’t create new UsersService() manually.

- Nest.js automatically injects the service into the controller.

- Achieved using TypeScript’s metadata + decorators.

2. How DI Works in Nest.js

Nest.js implements DI using an IoC container:

1. Define a Provider
   A provider (service, repository, helper, etc.) is marked with @Injectable().

2. Register the Provider
   Inside a module, providers are declared.

3. Inject the Provider
   Use the constructor to inject the provider wherever needed.

4. Nest.js IoC Container
   The container resolves dependencies automatically at runtime.

```
          ┌──────────────┐
          │   Client     │
          └──────┬───────┘
                 │ HTTP Request
          ┌──────▼────────┐
          │  Controller   │  <-- Injects Service
          └──────┬────────┘
                 │ Calls
          ┌──────▼────────┐
          │   Service     │  <-- Injects Repository
          └──────┬────────┘
                 │ Calls
          ┌──────▼────────┐
          │ Repository    │
          └──────┬────────┘
                 │ Uses
          ┌──────▼────────┐
          │  Database     │
          └───────────────┘
```

# What are guards, interceptors, and pipes in Nest.js?

| **Feature**     | **Guards** 🛡️        | **Interceptors** 🎯       | **Pipes** 🚰              |
| --------------- | -------------------- | ------------------------- | ------------------------- |
| **Purpose**     | Allow/Deny requests  | Transform req/res         | Validate & Transform data |
| **Executes**    | Before route handler | Before & after controller | Before controller         |
| **Interface**   | `CanActivate`        | `NestInterceptor`         | `PipeTransform`           |
| **Common Use**  | Auth, RBAC           | Logging, Caching, Format  | Validation, DTO mapping   |
| **Return Type** | `true/false`         | Observable (RxJS)         | Transformed data          |
| **Scope**       | Controller/Route     | Controller/Route/Global   | Controller/Route/Global   |

Q1. What are Guards in Nest.js?

Guards control whether a request is allowed to access a route or not.
They implement the CanActivate interface and are mainly used for authentication and authorization.

Q2. What are Interceptors in Nest.js?

Interceptors allow us to intercept requests and responses to transform, log, cache, or monitor performance.
They run before and after the controller logic.

Q3. What are Pipes in Nest.js?

Pipes are used for validation and transformation of incoming request data.
They execute before the route handler and can automatically reject invalid requests.

```
          ┌───────────────┐
          │   Incoming    │
          │   Request     │
          └──────┬────────┘
                 │
          ┌──────▼────────┐
          │    Guards     │  → Decide access (Auth / RBAC)
          └──────┬────────┘
                 │
          ┌──────▼────────┐
          │ Interceptors  │  → Logging / Transformations (before)
          └──────┬────────┘
                 │
          ┌──────▼────────┐
          │     Pipes     │  → Validate & Transform data
          └──────┬────────┘
                 │
          ┌──────▼────────┐
          │  Controller   │
          └──────┬────────┘
                 │
          ┌──────▼────────┐
          │   Service     │
          └──────┬────────┘
                 │
          ┌──────▼────────┐
          │ Interceptors  │  → Transform response (after)
          └──────┬────────┘
                 │
          ┌──────▼────────┐
          │   Response    │
          └───────────────┘

```

# How to handle validation in Nest.js using class-validator?

```
| **Decorator**   | **Purpose**                   | **Example**            |
| --------------- | ----------------------------- | ---------------------- |
| `@IsString()`   | Checks if value is a string   | `@IsString()`          |
| `@IsInt()`      | Checks if value is an integer | `@IsInt()`             |
| `@IsEmail()`    | Validates email format        | `@IsEmail()`           |
| `@IsBoolean()`  | Validates boolean values      | `@IsBoolean()`         |
| `@IsDate()`     | Checks if value is a Date     | `@IsDate()`            |
| `@Min()`        | Minimum number allowed        | `@Min(18)`             |
| `@Max()`        | Maximum number allowed        | `@Max(60)`             |
| `@MinLength()`  | Minimum string length         | `@MinLength(3)`        |
| `@MaxLength()`  | Maximum string length         | `@MaxLength(50)`       |
| `@IsOptional()` | Makes a field optional        | `@IsOptional()`        |
| `@Matches()`    | Regex-based validation        | `@Matches(/^[A-Z]+$/)` |
```

# Principles of REST architecture.

| **Principle**                      | **Description**                                                              | **Example in API**                           |
| ---------------------------------- | ---------------------------------------------------------------------------- | -------------------------------------------- |
| 1. **Client-Server**               | Separation of concerns between client (UI) and server (data & logic).        | React frontend ↔ Nest.js backend             |
| 2. **Statelessness**               | Each request must contain all necessary info; server does not store session. | JWT-based auth instead of sessions           |
| 3. **Cacheability**                | Responses should be cacheable for better performance and scalability.        | `Cache-Control` headers                      |
| 4. **Uniform Interface**           | Consistent, standardized API design.                                         | `/users` for users, `/products` for products |
| 5. **Layered System**              | Architecture should allow multiple layers like load balancers, proxies, etc. | Nginx → API Gateway → Microservices          |
| 6. **Code on Demand** _(optional)_ | Server can send executable code to client if required.                       | Sending JS code dynamically                  |

# Difference between PUT and PATCH.

| Feature          | **PUT** 🟢                         | **PATCH** 🟡                          |
| ---------------- | ---------------------------------- | ------------------------------------- |
| **Purpose**      | **Replace** the entire resource    | **Update** part of the resource       |
| **Idempotent**   | ✅ Yes                             | ⚠️ Not always, but usually yes        |
| **Request Body** | Must contain the **full resource** | Only the **fields to update**         |
| **Performance**  | More expensive (sends full data)   | Lighter & faster (sends partial data) |
| **Use Case**     | Replace an object completely       | Modify specific fields                |

# What are idempotent methods?

1. What is Idempotence? 🧠

In REST API design, an idempotent HTTP method means:

    - Making the same request once or multiple times results in the same server state.

In other words:
📌 First request → changes the resource
📌 Subsequent identical requests → no additional changes

Even though the server response may vary, the server state remains consistent.

2. Idempotent vs Non-Idempotent

| **HTTP Method** | **Idempotent?** | **Explanation**                                                                                                                                |
| --------------- | --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **GET**         | ✅ Yes          | Fetching the same resource multiple times doesn’t change anything.                                                                             |
| **PUT**         | ✅ Yes          | Replacing the resource with the same data always results in the same state.                                                                    |
| **DELETE**      | ✅ Yes          | Deleting the same resource multiple times leaves the state unchanged after the first time.                                                     |
| **HEAD**        | ✅ Yes          | Fetches headers, no state change.                                                                                                              |
| **OPTIONS**     | ✅ Yes          | Returns allowed methods, no state change.                                                                                                      |
| **PATCH**       | ⚠️ Usually      | If implemented correctly, updating specific fields with the same data multiple times produces the same result, but it depends on server logic. |
| **POST**        | ❌ No           | Creating a new resource on every request changes the server state differently each time.                                                       |

# How to implement pagination in REST APIs?

| **Strategy**          | **Example**                         | **Best For**              | **Performance**          |
| --------------------- | ----------------------------------- | ------------------------- | ------------------------ |
| **Offset-Based**      | `?page=2&limit=10`                  | Simple APIs               | ❌ Slower for large data |
| **Cursor-Based**      | `?cursor=last_id&limit=10`          | Real-time, large datasets | ✅ Faster                |
| **Keyset Pagination** | `?after=2023-08-01&limit=10`        | Sorted data APIs          | ✅ Efficient             |
| **Seek Pagination**   | Uses indexed fields to fetch chunks | Financial apps, chat apps | ✅ Best for scaling      |

| Feature               | **Offset Pagination**                   | **Cursor Pagination**    |
| --------------------- | --------------------------------------- | ------------------------ |
| **Easy to implement** | ✅ Yes                                  | ❌ No                    |
| **Performance**       | ❌ Slow on large datasets               | ✅ Fast                  |
| **Stable Results**    | ❌ Can skip data if records are deleted | ✅ Always consistent     |
| **Best Use Case**     | Small & simple APIs                     | Large real-time datasets |
