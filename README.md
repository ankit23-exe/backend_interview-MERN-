# Backend Interview Preparation (MERN)

A curated list of questions and notes to help you prepare for backend interviews, especially focused on the MERN stack.

---


## Table of Contents
- [Node Basics and Fundamentals](#node-basics-and-fundamentals)
- [Main Features of Node](#main-features-of-node)
- [Project Setup and Modules](#project-setup-and-modules)
- [Top Built-in Modules](#top-built-in-modules)
- [Express Framework - Basics](#express-framework---basics)
- [Express Framework - Middleware](#express-framework---middleware)
- [Express Framework - Types of Middleware](#express-framework---types-of-middleware)
- [Express Framework - Routing](#express-framework---routing)
- [Express Framework - Additional Routing Questions](#express-framework---additional-routing-questions)
- [Express Framework - Template Engines](#express-framework---template-engines)
- [REST API - Basics](#rest-api---basics)
- [REST API - HTTP Methods and Status Codes](#rest-api---http-methods-and-status-codes)
- [REST API - CORS, Serialization, and Other Topics](#rest-api---cors-serialization-and-other-topics)
- [REST API - Authentication and Authorization](#rest-api---authentication-and-authorization)
- [Random Topics - Error Handling and Debugging](#random-topics---error-handling-and-debugging)
- [MongoDB](#mongodb)

---


## Node Basics and Fundamentals

1. What is Node.js?

**Answer:**
**Node is a run time environment for JavaScript. Initially, when we had to run JS code, we used to run it in the browser, but with Node we can run JS outside the browser and it's used to create servers.**

Node.js is an open-source, cross-platform JavaScript runtime environment that allows you to execute JavaScript code on the server side. It is built on Chrome's V8 JavaScript engine and enables the development of scalable network applications. Node.js uses an event-driven, non-blocking I/O model, making it efficient for real-time applications.

<br>

2. What is the difference between a framework and a runtime environment?

**Answer:**
**JavaScript is a language (scripting), Express is a framework, and Node is a runtime environment. Similarly, Python (language), Django (framework), CPython (runtime); Java (language), Spring (framework), JVM (runtime).**

A framework is a set of tools and libraries that simplifies the development process by providing structure and reusable components. A runtime environment provides the necessary conditions and resources to execute code written in a specific language.

<br>

3. What is the difference between Node.js and Express.js?

**Answer:**
**Node.js is a runtime environment for executing JavaScript on the server, while Express.js is a web application framework built on top of Node.js that simplifies building web servers and APIs.**

Node.js provides the core functionality to run JavaScript outside the browser, whereas Express.js offers a higher-level abstraction for handling HTTP requests, routing, middleware, and more, making web development faster and easier.

<br>

4. What are the differences between client-side and server-side?

**Answer:**
**Client-side runs on the user's web browser, using HTML, CSS, and JavaScript, and has access to objects like document, window, and navigator. Server-side (Node.js/server) runs on the server, uses JavaScript, does not have access to browser-specific objects, but can handle requests, responses, server, and database objects.**

Client-side is responsible for UI display, user interactions, and client-side logic. Server-side handles business logic, data storage/access, authentication, and authorization. See the table below for a summary:

|                | Client-Side (Browser)                | Server-Side (Node.js/Server)           |
|----------------|--------------------------------------|----------------------------------------|
| Environment    | Runs on the user's web browser       | Runs on the server                     |
| Languages      | HTML, CSS, JavaScript                | JavaScript                             |
| Browser Objects| Yes (document, window, navigator)    | No                                     |
| Server Objects | No                                   | Yes (request, response, server, db)    |
| Responsibilities| UI display, interactions, client logic| Business logic, data, auth, etc.      |

<br>

## Main Features of Node

5. What are the seven main features of Node?

**Answer:**
1. **Asynchronous and Event-Driven:** Node.js uses non-blocking I/O, so operations like reading files or querying databases do not block the main thread.
2. **Single-Threaded but Highly Scalable:** Node.js uses a single-threaded event loop, but can handle many connections at once.
3. **Very Fast:** Built on Chrome's V8 JavaScript engine, Node.js executes code quickly.
4. **No Buffering:** Node.js applications output data in chunks, so there is no buffering.
5. **Cross-Platform:** Node.js runs on Windows, Linux, and macOS.
6. **Large Ecosystem:** npm provides thousands of reusable packages.
7. **Built-in Modules:** Node.js comes with many useful modules (fs, path, os, events, http, etc.).

<br>

6. What is single-threaded programming?

**Answer:**
Single-threaded programming means the program runs in a single sequence of instructions (one thread). Node.js uses a single main thread to handle all requests, but uses asynchronous callbacks to manage multiple tasks efficiently.

<br>

7. What is synchronous programming?

**Answer:**
Synchronous programming means tasks are performed one after another. Each operation waits for the previous one to finish before starting. Example:
```js
console.log('A');
console.log('B');
// Output: A B
```

<br>

8. What is multi-threaded programming?

**Answer:**
Multi-threaded programming uses multiple threads to perform tasks in parallel. This is common in languages like Java or C++. Node.js is single-threaded by default, but can use child processes or worker threads for CPU-intensive tasks.

<br>

9. What is asynchronous programming?

**Answer:**
Asynchronous programming allows tasks to start and finish independently of each other. Node.js uses callbacks, promises, and async/await to handle asynchronous operations. Example:
```js
console.log('A');
setTimeout(() => console.log('B'), 1000);
console.log('C');
// Output: A C B
```

<br>

10. What is the difference between synchronous and asynchronous programming?

**Answer:**
Synchronous: Each task waits for the previous one to finish. Blocking.
Asynchronous: Tasks can start before previous ones finish. Non-blocking.

<br>

11. What are events, event emitter, event queue, event loop, and event-driven in Node?

**Answer:**
- **Events:** Actions or occurrences (like a file read or HTTP request) that Node.js can respond to.
- **Event Emitter:** A class in Node.js that allows you to create, fire, and listen for your own events.
- **Event Queue:** A queue where events are stored before being processed.
- **Event Loop:** The mechanism that checks the event queue and processes events one by one.
- **Event-Driven:** Node.js is designed to react to events, making it efficient for I/O operations.

Example:
```js
const EventEmitter = require('events');
const emitter = new EventEmitter();
emitter.on('greet', () => console.log('Hello!'));
emitter.emit('greet');
```

<br>

12. What are the main features and advantages of Node?

**Answer:**
- **Fast and efficient:** Built on V8 engine, non-blocking I/O.
- **Scalable:** Handles many connections at once.
- **Large ecosystem:** npm provides many packages.
- **Cross-platform:** Runs on Windows, Linux, macOS.
- **Real-time applications:** Great for chat, games, and collaborative tools.

<br>

13. What are the disadvantages of Node? When to use or when not to use Node?

**Answer:**
**Disadvantage of Node is, it can't be used for CPU intensive tasks. Node can be used where we need real-time applications, like chat applications.**

Node.js is single-threaded and event-driven, which makes it highly efficient for I/O-bound and real-time applications (such as chat apps, collaborative tools, and streaming services). However, it is not suitable for CPU-intensive operations (like heavy computations, image/video processing, or scientific calculations), as these can block the event loop and degrade performance for all users.

**When to use Node.js:**
- Real-time applications (chat, collaboration tools)
- REST APIs and microservices
- Streaming applications
- Single Page Applications (SPAs) backend

**When not to use Node.js:**
- Applications with heavy CPU-bound processing
- Applications requiring complex multi-threading

<br>

## Project Setup and Modules

14. How to set up a Node project?

**Answer:**
To set up a Node.js project:
1. Create a new folder for your project.
2. Open a terminal in that folder and run:
	```bash
	npm init -y
	```
	This creates a `package.json` file with default values.
3. Install any dependencies you need, for example:
	```bash
	npm install express
	```
4. Create your main file (e.g., `index.js`) and start coding!

<br>

15. What is npm? What is the role of the node_modules folder in your project?

**Answer:**
`npm` (Node Package Manager) is the default package manager for Node.js. It helps you install, update, and manage third-party packages (libraries) for your project.

The `node_modules` folder stores all the installed packages and their dependencies for your project. You should not edit files in this folder directly.

<br>

16. What are Node modules?

**Answer:**
Modules in Node.js are reusable blocks of code whose existence does not impact other code unless explicitly imported. They help organize your code into smaller, manageable files.

**Types of modules:**
- **Built-in modules:** Provided by Node.js (e.g., `fs`, `path`, `os`, `events`, `http`).
- **Local modules:** Custom modules you create in your project.
- **Third-party modules:** Installed from npm (e.g., `express`, `mongoose`).

<br>

17. What is the role of the package.json file in Node?

**Answer:**
The `package.json` file is the heart of any Node.js project. It contains metadata about your project (name, version, description), lists dependencies, and can define scripts for running tasks (like `npm start`).

<br>

18. What are modules in Node? What is the difference between a function and a module?

**Answer:**
A function is a block of code designed to perform a particular task. A module is a file or collection of functions, objects, or variables that can be reused in other files. Modules help keep code organized and maintainable.

<br>

19. How many ways are there to export a module?

**Answer:**
There are two main ways to export from a module in Node.js:
1. `module.exports = something;` (exports a single value)
2. `exports.something = something;` (exports multiple properties)

Example:
```js
// Exporting a single function
module.exports = function greet() { console.log('Hello!'); };

// Exporting multiple functions
exports.add = (a, b) => a + b;
exports.sub = (a, b) => a - b;
```

<br>

20. What will happen if you do not export the module?

**Answer:**
If you do not export anything from a module, its code cannot be accessed or used in other files. The module will run if required, but nothing will be available to the importing file.

<br>

21. How to import single or multiple functions from a module?

**Answer:**
You can import modules using `require()`:
```js
// Importing a single function
const greet = require('./greet');

// Importing multiple functions
const { add, sub } = require('./math');
```

<br>

22. What is the module wrapper function?

**Answer:**
Every Node.js module is wrapped in a function before it is executed. This provides scope and gives access to variables like `exports`, `require`, `module`, `__filename`, and `__dirname`.

Example (simplified):
```js
(function(exports, require, module, __filename, __dirname) {
	// Your module code here
});
```

<br>

23. What are the types of modules in Node?

**Answer:**
**Types of modules:**
- **Built-in modules:** Provided by Node.js (e.g., `fs`, `path`, `os`, `events`, `http`).
- **Local modules:** Custom modules you create in your project.
- **Third-party modules:** Installed from npm (e.g., `express`, `mongoose`).

<br>

## Top Built-in Modules

24. What are the top five built-in modules commonly used in Node projects?

**Answer:**
The top 5 built-in modules in Node.js are:
- `fs` (File System)
- `path`
- `os`
- `events`
- `http`

<br>

25. Explain the role of the fs module. Name some functions of it.

**Answer:**
The `fs` module allows you to work with the file system (read, write, update, delete files and folders).

Common methods:
- `fs.readFile()`
- `fs.writeFile()`
- `fs.appendFile()`
- `fs.unlink()`
- `fs.readdir()`

Example:
```js
const fs = require('fs');
fs.readFile('file.txt', 'utf8', (err, data) => {
	if (err) throw err;
	console.log(data);
});
```

<br>

26. Explain the role of the path module. Name some functions of it.

**Answer:**
The `path` module provides utilities for working with file and directory paths.

Common methods:
- `path.join()`
- `path.resolve()`
- `path.basename()`
- `path.dirname()`
- `path.extname()`

Example:
```js
const path = require('path');
console.log(path.join(__dirname, 'file.txt'));
```

<br>

27. Explain the role of the OS module. Name some functions of it.

**Answer:**
The `os` module provides information about the operating system.

Common methods:
- `os.platform()`
- `os.arch()`
- `os.cpus()`
- `os.freemem()`
- `os.homedir()`

Example:
```js
const os = require('os');
console.log(os.platform());
```

<br>

28. Explain the role of the events module. How to handle events in Node?

**Answer:**
The `events` module allows you to create, fire, and listen for custom events.

Example:
```js
const EventEmitter = require('events');
const emitter = new EventEmitter();
emitter.on('greet', () => console.log('Hello!'));
emitter.emit('greet');
```

<br>

29. What are event arguments?

**Answer:**
Event arguments are values/data passed to event listeners when an event is emitted.

Example:
```js
emitter.on('greet', (name) => console.log('Hello', name));
emitter.emit('greet', 'Alice'); // Output: Hello Alice
```

<br>

30. What is the difference between a function and an event?

**Answer:**
A function is a block of code that runs when called. An event is a signal that something has happened, and you can attach functions (listeners) to respond when the event occurs.

<br>

31. What is the role of the HTTP module in Node?

**Answer:**
The `http` module allows you to create HTTP servers and clients. It is the foundation for building web servers in Node.js.

Example:
```js
const http = require('http');
const server = http.createServer((req, res) => {
	res.end('Hello World');
});
server.listen(3000);
```

<br>

32. What is the role of the createServer method of the HTTP module?

**Answer:**
`http.createServer()` creates a new HTTP server instance. You provide a callback function to handle incoming requests and send responses.

Example:
```js
const http = require('http');
const server = http.createServer((req, res) => {
	res.writeHead(200, { 'Content-Type': 'text/plain' });
	res.end('Server running!');
});
server.listen(3000);
```

<br>

## Express Framework - Basics

33. What are the advantages of using Express with Node?

**Answer:**
Express.js offers several key advantages:
- **Simplified web development:** Easy-to-use routing and middleware
- **Middleware support:** Extensive ecosystem of middleware
- **Flexible routing system:** Handle URLs and HTTP methods easily
- **Template engine integration:** Support for various template engines
- **Large community and ecosystem**

<br>

34. How do you install Express in a Node project?

**Answer:**
```bash
npm init -y              # Initialize package.json if not already done
npm install express      # Install Express
```

<br>

35. How to create an HTTP server using Express.js?

**Answer:**
```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send('Hello World!');
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

<br>

36. How do you create and start the Express application?

**Answer:**
Basic structure of an Express application:
```javascript
// 1. Import Express
const express = require('express');

// 2. Create Express app
const app = express();

// 3. Add middleware
app.use(express.json());
app.use(express.urlencoded({ extended: true }));

// 4. Define routes
app.get('/', (req, res) => {
    res.send('Welcome!');
});

// 5. Start the server
app.listen(3000, () => {
    console.log('Server is running');
});
```

<br>

## Express Framework - Middleware

37. What is middleware in Express.js and when to use them?

**Answer:**
Middleware functions are functions that have access to the request object (req), response object (res), and the next middleware function. They can:
- Execute any code
- Modify request and response objects
- End the request-response cycle
- Call the next middleware

Key advantages:
- **Modularity:** Break down application logic
- **Reusability:** Use middleware across different routes
- **Improve request handling**
- **Flexible control flow**

<br>

38. How to implement middleware in Express?

**Answer:**
```javascript
// Custom middleware example
const loggerMiddleware = (req, res, next) => {
    console.log(`${req.method} ${req.path} - ${new Date()}`);
    next();
};

// Using middleware
app.use(loggerMiddleware);

// Route-specific middleware
app.get('/protected', authMiddleware, (req, res) => {
    res.send('Protected route');
});
```

<br>

39. What is the purpose of the app.use function in Express?

**Answer:**
`app.use()` is used to mount middleware functions at a specified path. If no path is specified, the middleware is executed for every request.

Example:
```javascript
// Global middleware
app.use(express.json());

// Path-specific middleware
app.use('/api', authMiddleware);
```

<br>

40. What is the purpose of the next parameter in Express.js?

**Answer:**
The `next` function calls the next middleware in the stack. If you don't call `next()`, the request will be left hanging.

```javascript
app.use((req, res, next) => {
    console.log('First middleware');
    next(); // Pass control to next middleware
});
```

<br>

41. How to use middleware globally for a specific route?

**Answer:**
```javascript
// Global middleware
app.use(express.json());

// Route-specific middleware
app.use('/api', authMiddleware);

// Specific route with multiple middleware
app.get('/protected', authMiddleware, roleMiddleware, (req, res) => {
    res.send('Protected content');
});
```

<br>

42. What is the request pipeline in Express?

**Answer:**
The request pipeline is the sequence of middleware functions that a request goes through from receiving the request to sending the response:

1. Built-in middleware (express.json, express.urlencoded)
2. Custom application middleware
3. Router middleware
4. Route handler
5. Error handling middleware

<br>

## Express Framework - Types of Middleware

43. What are the types of middleware in Express.js?

**Answer:**
There are five types of middleware in Express:
1. **Application-level middleware** - Using `app.use()`
2. **Router-level middleware** - Using `router.use()`
3. **Built-in middleware** - `express.json()`, `express.static()`
4. **Error-handling middleware** - Handles errors
5. **Third-party middleware** - Like `morgan`, `express.json`, `express.urlencoded`, `express.static`

<br>

44. What is the difference between application-level and router-level middleware?

**Answer:**
**Application-level middleware** applies to all routes:
```javascript
app.use((req, res, next) => {
    console.log('App level middleware');
    next();
});
```

**Router-level middleware** applies only to specific router instance:
```javascript
const router = express.Router();
router.use((req, res, next) => {
    console.log('Router level middleware');
    next();
});
```

<br>

45. What is error-handling middleware and how to implement it?

**Answer:**
Error-handling middleware has four parameters (err, req, res, next) and handles errors in your application:

```javascript
app.use((err, req, res, next) => {
    console.error(err.stack);
    res.status(500).send('Something broke!');
});

// Usage
app.get('/error', (req, res, next) => {
    try {
        throw new Error('Test error');
    } catch (err) {
        next(err);
    }
});
```

<br>

46. If you have five middlewares, then in which middleware will you do the error handling?

**Answer:**
Error handling middleware should be placed at the end of the middleware stack, after all other middleware and routes. This ensures it can catch errors from any previous middleware.

```javascript
app.use(express.json());
app.use(logger);
app.use(auth);
app.use(routes);
// Error handler last
app.use((err, req, res, next) => {
    res.status(500).send('Error occurred');
});
```

<br>

47. What is built-in middleware? How to serve static files from Express.js?

**Answer:**
Built-in middleware comes with Express. Common examples:
- `express.json()` - Parses JSON payloads
- `express.urlencoded()` - Parses URL-encoded bodies
- `express.static()` - Serves static files

Example serving static files:
```javascript
// Serve files from 'public' directory
app.use(express.static('public'));
```

<br>

48. What are third-party middleware? Give some examples?

**Answer:**
Third-party middleware are external packages that add functionality to Express apps.
Common examples:
- **morgan** - HTTP request logger
- **cors** - Enable CORS
- **helmet** - Security headers
- **body-parser** - Parse request bodies
- **cookie-parser** - Parse cookies

<br>

49. Can you summarize all the types of middleware?

**Answer:**
Here's a summary of all middleware types in Express:

1. **Application-level Middleware:**
```javascript
app.use((req, res, next) => {
    console.log('Time:', Date.now());
    next();
});
```

2. **Router-level Middleware:**
```javascript
const router = express.Router();
router.use((req, res, next) => {
    console.log('Router Specific');
    next();
});
```

3. **Built-in Middleware:**
```javascript
app.use(express.json());
app.use(express.static('public'));
app.use(express.urlencoded({ extended: true }));
```

4. **Error-handling Middleware:**
```javascript
app.use((err, req, res, next) => {
    console.error(err.stack);
    res.status(500).send('Something broke!');
});
```

5. **Third-party Middleware:**
```javascript
const morgan = require('morgan');
const cors = require('cors');
app.use(morgan('dev'));
app.use(cors());
```

<br>

50. What are the advantages of using middleware in Express.js?

**Answer:**
Key advantages of using middleware:

1. **Code Reusability:**
```javascript
// Reusable authentication middleware
const auth = (req, res, next) => {
    if (!req.user) return res.status(401).send('Unauthorized');
    next();
};
app.use('/protected', auth);
```

2. **Request Processing:**
```javascript
app.use((req, res, next) => {
    req.requestTime = Date.now();
    next();
});
```

3. **Error Handling:**
```javascript
app.use((err, req, res, next) => {
    logger.error(err);
    res.status(500).send('Server Error');
});
```

4. **Security:**
```javascript
const helmet = require('helmet');
app.use(helmet());  // Adds security headers
```

5. **Logging:**
```javascript
app.use(morgan('combined'));  // HTTP request logging
```

<br>

## Express Framework - Routing

51. What is routing in Express?

**Answer:**
Routing determines how an application responds to client requests to specific endpoints (URLs).

```javascript
// Basic routing
app.get('/', (req, res) => {
    res.send('Home page');
});

app.post('/api/users', (req, res) => {
    // Create user
});

// Route parameters
app.get('/users/:id', (req, res) => {
    const userId = req.params.id;
    res.send(`User ${userId}`);
});
```

<br>

52. What is the difference between middleware and routing in Express?

**Answer:**
- **Middleware** processes requests before they reach route handlers
- **Routing** determines which handler receives the request

```javascript
// Middleware example
app.use((req, res, next) => {
    console.log('Processing request...');
    next();
});

// Route example
app.get('/users', (req, res) => {
    res.send('Users list');
});

// Combined example
app.get('/admin', 
    authMiddleware,    // Middleware
    (req, res) => {   // Route handler
        res.send('Admin panel');
    }
);
```

<br>

53. How to implement routing? How do you define routes in Express?

**Answer:**
Routes can be defined in several ways:

1. **Basic Routes:**
```javascript
app.get('/users', (req, res) => {
    res.json(users);
});

app.post('/users', (req, res) => {
    users.push(req.body);
    res.status(201).json(req.body);
});
```

2. **Route Parameters:**
```javascript
app.get('/users/:id', (req, res) => {
    const user = users.find(u => u.id === req.params.id);
    res.json(user);
});
```

3. **Query Strings:**
```javascript
app.get('/search', (req, res) => {
    const { q } = req.query;
    res.json({ searchTerm: q });
});
```

<br>

54. How to handle routing in Express real applications?

**Answer:**
In real applications, routes are typically organized using Express Router:

```javascript
// userRoutes.js
const express = require('express');
const router = express.Router();

router.get('/', userController.getAll);
router.post('/', userController.create);
router.get('/:id', userController.getOne);
router.put('/:id', userController.update);
router.delete('/:id', userController.delete);

module.exports = router;

// app.js
const userRoutes = require('./routes/userRoutes');
app.use('/api/users', userRoutes);
```

<br>

55. What are route handlers?

**Answer:**
Route handlers are functions that process requests for specific routes:

```javascript
// Simple route handler
app.get('/hello', (req, res) => {
    res.send('Hello World!');
});

// Handler with middleware
app.get('/protected', 
    authMiddleware,
    (req, res) => {
        res.send('Protected content');
    }
);

// Multiple handlers
app.get('/complex',
    validateRequest,
    checkPermissions,
    processRequest,
    sendResponse
);
```

<br>

56. What are route parameters in Express?

**Answer:**
Route parameters are named URL segments used to capture values:

```javascript
// Single parameter
app.get('/users/:id', (req, res) => {
    console.log(req.params.id);
    res.send(`User ${req.params.id}`);
});

// Multiple parameters
app.get('/users/:userId/posts/:postId', (req, res) => {
    const { userId, postId } = req.params;
    res.send(`User ${userId}, Post ${postId}`);
});

// Optional parameters
app.get('/users/:id?', (req, res) => {
    if (req.params.id) {
        res.send(`User ${req.params.id}`);
    } else {
        res.send('All users');
    }
});
```

<br>

## Express Framework - Additional Routing Questions

57. What are the router object and router methods, and how to implement them?

**Answer:**
Router object provides a way to create modular route handlers:

```javascript
const express = require('express');
const router = express.Router();

// Router methods
router.get('/', (req, res) => {});
router.post('/', (req, res) => {});
router.put('/:id', (req, res) => {});
router.delete('/:id', (req, res) => {});

// Router middleware
router.use(authMiddleware);

// Export router
module.exports = router;
```

<br>

58. What are the types of router methods?

**Answer:**
Express router supports all HTTP methods:

```javascript
// Common router methods
router.get('/users', handler);     // GET request
router.post('/users', handler);    // POST request
router.put('/users/:id', handler); // PUT request
router.delete('/users/:id', handler); // DELETE request
router.patch('/users/:id', handler);  // PATCH request

// Special methods
router.all('/api/*', handler);     // Matches all methods
router.param('id', handler);       // Parameter middleware
```

<br>

59. What is the difference between app.get and router.get methods?

**Answer:**
- `app.get`: Defines routes at application level
- `router.get`: Defines routes at router level (modular)

```javascript
// app.get - Application level
app.get('/users', (req, res) => {
    res.send('Users');
});

// router.get - Router level
const router = express.Router();
router.get('/', (req, res) => {
    res.send('Users');
});
app.use('/users', router);
```

<br>

60. What is Express.Router in Express.js?

**Answer:**
Express.Router is a mini-app capable of performing middleware and routing functions:

```javascript
// userRoutes.js
const router = express.Router();

router.use(authMiddleware);

router.get('/', (req, res) => {
    res.json(users);
});

router.post('/', (req, res) => {
    users.push(req.body);
    res.status(201).json(req.body);
});

module.exports = router;

// app.js
const userRoutes = require('./routes/userRoutes');
app.use('/api/users', userRoutes);
```

<br>

61. Share a real application use of routing.

**Answer:**
Here's a typical example of a blog API:

```javascript
// routes/blogRoutes.js
const router = express.Router();

// Middleware
router.use(authMiddleware);

// Post routes
router.get('/', blogController.getAllPosts);
router.post('/', blogController.createPost);
router.get('/:id', blogController.getPost);
router.put('/:id', blogController.updatePost);
router.delete('/:id', blogController.deletePost);

// Comment routes
router.get('/:postId/comments', commentController.getComments);
router.post('/:postId/comments', commentController.addComment);

module.exports = router;

// app.js
const blogRoutes = require('./routes/blogRoutes');
app.use('/api/posts', blogRoutes);
```

<br>

62. What is route chaining in Express?

**Answer:**
Route chaining allows multiple route handlers on same path:

```javascript
router.route('/users')
    .get((req, res) => {
        res.json(users);
    })
    .post((req, res) => {
        users.push(req.body);
        res.status(201).json(req.body);
    });

router.route('/users/:id')
    .get((req, res) => {
        res.json(users[req.params.id]);
    })
    .put((req, res) => {
        users[req.params.id] = req.body;
        res.json(req.body);
    })
    .delete((req, res) => {
        users.splice(req.params.id, 1);
        res.status(204).send();
    });
```

<br>

63. What is route nesting in Express?

**Answer:**
Route nesting means organizing routes hierarchically:

```javascript
const express = require('express');
const router = express.Router();

// Parent route
router.get('/', (req, res) => {
    res.send('Users list');
});

// Nested routes
router.get('/:userId/posts', (req, res) => {
    res.send(`Posts of user ${req.params.userId}`);
});

router.get('/:userId/posts/:postId', (req, res) => {
    res.send(`Post ${req.params.postId} of user ${req.params.userId}`);
});
```

<br>

64. How to implement route nesting in Express?

**Answer:**
Implement nested routes using multiple routers:

```javascript
// userRoutes.js
const express = require('express');
const userRouter = express.Router();
const postRouter = express.Router({ mergeParams: true });

// Nest post router under user router
userRouter.use('/:userId/posts', postRouter);

// User routes
userRouter.get('/', (req, res) => {
    res.send('Users list');
});

// Post routes (nested)
postRouter.get('/', (req, res) => {
    res.send(`Posts for user ${req.params.userId}`);
});

postRouter.post('/', (req, res) => {
    res.send(`Created post for user ${req.params.userId}`);
});

module.exports = userRouter;
```

<br>

## Express Framework - Template Engines

65. What are template engines in Express?

**Answer:**
Template engines allow dynamic content generation in HTML:

```javascript
// Setup template engine
app.set('view engine', 'ejs');
app.set('views', './views');

// Using templates
app.get('/', (req, res) => {
    res.render('index', {
        title: 'Home',
        user: { name: 'John' }
    });
});
```

<br>

66. Name some template engine libraries.

**Answer:**
Popular template engines for Express:
- **EJS** (Embedded JavaScript)
- **Pug** (formerly Jade)
- **Handlebars**
- **Nunjucks**
- **Mustache**

Example with EJS:
```javascript
// Setup
app.set('view engine', 'ejs');

// Template (index.ejs)
<h1><%= title %></h1>
<% if (user) { %>
    <p>Welcome, <%= user.name %></p>
<% } %>
```

<br>

67. How to implement the EJS templating engine in an Express application?

**Answer:**
```javascript
// 1. Install EJS
// npm install ejs

// 2. Setup EJS
const express = require('express');
const app = express();

app.set('view engine', 'ejs');
app.set('views', './views');

// 3. Create template (views/index.ejs)
/*
<!DOCTYPE html>
<html>
<head>
    <title><%= title %></title>
</head>
<body>
    <h1><%= title %></h1>
    <% if (user) { %>
        <p>Welcome, <%= user.name %></p>
    <% } %>
</body>
</html>
*/

// 4. Use template
app.get('/', (req, res) => {
    res.render('index', {
        title: 'Home Page',
        user: { name: 'John' }
    });
});
```

<br>

## REST API - Basics

68. What are REST and RESTful API?

**Answer:**
REST (Representational State Transfer) is an architectural style for designing networked applications. A RESTful API follows REST principles:

1. **Client-Server Architecture**
2. **Stateless Communication**
3. **Cacheable**
4. **Uniform Interface**
5. **Layered System**

Example of a RESTful API:
```javascript
// RESTful User API
app.get('/api/users', (req, res) => {});        // Get all users
app.post('/api/users', (req, res) => {});       // Create user
app.get('/api/users/:id', (req, res) => {});    // Get one user
app.put('/api/users/:id', (req, res) => {});    // Update user
app.delete('/api/users/:id', (req, res) => {}); // Delete user
```

<br>

69. What are the HTTP request and HTTP response structure in the UI and REST API?

**Answer:**
**HTTP Request structure:**
```javascript
// Request
{
    method: 'POST',
    url: '/api/users',
    headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer token123'
    },
    body: {
        name: 'John',
        email: 'john@example.com'
    }
}

// Response
{
    status: 201,
    headers: {
        'Content-Type': 'application/json'
    },
    body: {
        id: 1,
        name: 'John',
        email: 'john@example.com'
    }
}
```

Example in Express:
```javascript
app.post('/api/users', (req, res) => {
    // Request handling
    console.log(req.method);     // POST
    console.log(req.path);       // /api/users
    console.log(req.headers);    // Headers object
    console.log(req.body);       // Request body

    // Response sending
    res.status(201)
       .header('Content-Type', 'application/json')
       .json({ id: 1, ...req.body });
});
```

<br>

70. What are the top five REST guidelines and the advantages of them?

**Answer:**
1. **Use HTTP Methods Correctly:**
```javascript
// GET - Read
app.get('/users', (req, res) => {});

// POST - Create
app.post('/users', (req, res) => {});

// PUT - Update
app.put('/users/:id', (req, res) => {});

// DELETE - Remove
app.delete('/users/:id', (req, res) => {});
```

2. **Use Proper Status Codes:**
```javascript
// Success responses
res.status(200).json(data);     // OK
res.status(201).json(newUser);  // Created
res.status(204).send();         // No Content

// Error responses
res.status(400).json({error: 'Bad Request'});
res.status(401).json({error: 'Unauthorized'});
res.status(404).json({error: 'Not Found'});
```

3. **Use Proper Resource Naming:**
```javascript
// Good
app.get('/api/users');
app.get('/api/users/:id/posts');

// Bad
app.get('/api/getUsers');
app.get('/api/user-posts/:id');
```

4. **Version Your API:**
```javascript
app.use('/api/v1', v1Router);
app.use('/api/v2', v2Router);
```

5. **Use JSON for Data Exchange:**
```javascript
app.use(express.json());

app.post('/api/users', (req, res) => {
    const user = req.body;
    res.json(user);
});
```

<br>

71. What is the difference between REST API and SOAP API?

**Answer:**
Key differences between REST and SOAP:

1. **Data Format:**
```javascript
// REST - Uses JSON
app.get('/api/users', (req, res) => {
    res.json({
        name: 'John',
        email: 'john@example.com'
    });
});

// SOAP - Uses XML
/*
<soap:Envelope>
    <soap:Body>
        <GetUser>
            <name>John</name>
            <email>john@example.com</email>
        </GetUser>
    </soap:Body>
</soap:Envelope>
*/
```

2. **Protocol:**
- REST: Uses HTTP/HTTPS
- SOAP: Can use multiple protocols (HTTP, SMTP, etc.)

3. **Security:**
```javascript
// REST - Various options
app.use(helmet());  // Security headers
app.use(cors());    // CORS protection

// SOAP - Built-in security (WS-Security)
```

4. **Performance:**
- REST: Lightweight, faster
- SOAP: More overhead, slower

<br>

## REST API - HTTP Methods and Status Codes

72. What are HTTP verbs and HTTP methods?

**Answer:**
HTTP verbs/methods define the action to perform on resources:

```javascript
// GET - Retrieve data
app.get('/users', (req, res) => {
    res.json(users);
});

// POST - Create new resource
app.post('/users', (req, res) => {
    const newUser = req.body;
    users.push(newUser);
    res.status(201).json(newUser);
});

// PUT - Update existing resource
app.put('/users/:id', (req, res) => {
    users[req.params.id] = req.body;
    res.json(req.body);
});

// DELETE - Remove resource
app.delete('/users/:id', (req, res) => {
    users.splice(req.params.id, 1);
    res.status(204).send();
});

// PATCH - Partial update
app.patch('/users/:id', (req, res) => {
    Object.assign(users[req.params.id], req.body);
    res.json(users[req.params.id]);
});
```

<br>

73. What are the GET, POST, PUT, and DELETE HTTP methods?

**Answer:**
Each HTTP method serves a specific purpose:

**GET:**
```javascript
// Retrieve data
app.get('/users', (req, res) => {
    // Returns list of users
    res.json(users);
});
```

**POST:**
```javascript
// Create new resource
app.post('/users', (req, res) => {
    const newUser = req.body;
    users.push(newUser);
    res.status(201).json(newUser);
});
```

**PUT:**
```javascript
// Update entire resource
app.put('/users/:id', (req, res) => {
    const user = users.find(u => u.id === req.params.id);
    Object.assign(user, req.body);
    res.json(user);
});
```

**DELETE:**
```javascript
// Remove resource
app.delete('/users/:id', (req, res) => {
    users = users.filter(u => u.id !== req.params.id);
    res.status(204).send();
});
```

<br>

74. What is the difference between the PUT and PATCH methods?

**Answer:**
- **PUT:** Updates the entire resource. All fields must be sent.
- **PATCH:** Updates only specified fields of the resource.

Example:
```javascript
// PUT - Complete update
PUT /users/1
{
    "name": "John",
    "email": "john@example.com",
    "age": 30
}

// PATCH - Partial update
PATCH /users/1
{
    "email": "newemail@example.com"
}
```

<br>

75. Explain the concept of idempotent in RESTful API.

**Answer:**
An operation is idempotent if making multiple identical requests has the same effect as making a single request.

- **Idempotent methods:**
  - GET (reading same data)
  - PUT (setting to same value)
  - DELETE (resource already deleted)
  
- **Non-idempotent methods:**
  - POST (creates new resource each time)

<br>

76. What is the role of status codes in RESTful APIs?

**Answer:**
Status codes indicate the result of the HTTP request:

**1xx - Informational**
- 100 Continue
- 102 Processing

**2xx - Success**
- 200 OK
- 201 Created
- 204 No Content

**3xx - Redirection**
- 301 Moved Permanently
- 304 Not Modified

**4xx - Client Error**
- 400 Bad Request
- 401 Unauthorized
- 403 Forbidden
- 404 Not Found
- 422 Unprocessable Entity

**5xx - Server Error**
- 500 Internal Server Error
- 502 Bad Gateway
- 503 Service Unavailable

Example usage:
```javascript
app.post('/users', (req, res) => {
    if (!req.body.email) {
        return res.status(400).json({ error: 'Email required' });
    }
    // Create user
    res.status(201).json(newUser);
});
```

<br>

<br>

## REST API - CORS, Serialization, and Other Topics

77. What is CORS in RESTful APIs?

**Answer:**
CORS (Cross-Origin Resource Sharing) is a security mechanism that allows/restricts web applications from making requests to APIs that are hosted on different domains.

Example of CORS error:
```javascript
// Frontend (domain: example.com)
fetch('https://api.different-domain.com/data');  // CORS error!
```

<br>

78. How to remove CORS restriction on RESTful API?

**Answer:**
You can handle CORS in Express using the cors middleware:

```javascript
// Method 1: Enable all CORS requests
const cors = require('cors');
app.use(cors());

// Method 2: Custom CORS configuration
app.use(cors({
    origin: ['https://allowed-domain.com'],
    methods: ['GET', 'POST'],
    credentials: true
}));

// Method 3: Manual CORS headers
app.use((req, res, next) => {
    res.header('Access-Control-Allow-Origin', '*');
    res.header('Access-Control-Allow-Headers', 'Origin, X-Requested-With, Content-Type, Accept');
    next();
});
```

<br>

79. What are serialization and deserialization?

**Answer:**
- **Serialization:** Converting objects/data structures to a format that can be stored or transmitted (e.g., JSON string)
- **Deserialization:** Converting the serialized format back to objects/data structures

Example:
```javascript
// Serialization
const user = { name: 'John', age: 30 };
const serialized = JSON.stringify(user);  // Convert to string

// Deserialization
const deserialized = JSON.parse(serialized);  // Convert back to object
```

<br>

80. What are the types of serialization?

**Answer:**
Common serialization formats:
1. **JSON** - Most common for web APIs
2. **XML** - Used in SOAP APIs
3. **YAML** - Used in configuration
4. **Protocol Buffers** - Google's format
5. **MessagePack** - Binary JSON alternative

<br>

81. How to serialize and deserialize in Node.js?

**Answer:**
```javascript
// Using JSON
const object = { name: 'John', numbers: [1, 2, 3] };

// Serialize
const serialized = JSON.stringify(object);
// Save to file
fs.writeFileSync('data.json', serialized);

// Deserialize
const rawData = fs.readFileSync('data.json');
const deserialized = JSON.parse(rawData);

// Custom serialization
class User {
    constructor(name, age) {
        this.name = name;
        this.age = age;
    }

    toJSON() {
        return {
            name: this.name,
            age: this.age
        };
    }
}
```

<br>

82. Explain the concept of versioning in RESTful APIs.

**Answer:**
API versioning helps manage changes without breaking existing clients. Common approaches:

1. **URL Versioning:**
```javascript
app.use('/api/v1/users', userRouterV1);
app.use('/api/v2/users', userRouterV2);
```

2. **Header Versioning:**
```javascript
app.use((req, res, next) => {
    const version = req.headers['api-version'];
    // Route to appropriate handler
});
```

3. **Query Parameter:**
```javascript
/api/users?version=1
```

<br>

83. What is an API document? What are the popular documentation formats?

**Answer:**
API documentation describes how to use and integrate with an API. Popular formats/tools:

1. **Swagger/OpenAPI:**
```javascript
/**
 * @swagger
 * /api/users:
 *   get:
 *     description: Get all users
 *     responses:
 *       200:
 *         description: Returns users array
 */
```

2. **API Blueprint**
3. **RAML**
4. **Postman Collections**

Tools for documentation:
- Swagger UI
- ReDoc
- API Blueprint
- Postman

<br>

<br>

84. What is the typical structure of a REST API project in Node?

**Answer:**
A typical REST API project structure:
```
project-root/
├── config/                 # Configuration files
│   ├── database.js
│   └── env.js
├── controllers/           # Route handlers
│   ├── userController.js
│   └── productController.js
├── models/               # Database models
│   ├── User.js
│   └── Product.js
├── routes/              # API routes
│   ├── userRoutes.js
│   └── productRoutes.js
├── middleware/         # Custom middleware
│   ├── auth.js
│   └── error.js
├── utils/             # Helper functions
│   └── helpers.js
├── services/         # Business logic
│   └── userService.js
├── tests/           # Test files
├── app.js          # Express app setup
└── server.js       # Server entry point
```

Example implementation:
```javascript
// app.js
const express = require('express');
const app = express();
const userRoutes = require('./routes/userRoutes');

app.use(express.json());
app.use('/api/users', userRoutes);

// routes/userRoutes.js
const router = express.Router();
const { getUsers } = require('../controllers/userController');
router.get('/', getUsers);

// controllers/userController.js
const User = require('../models/User');
exports.getUsers = async (req, res) => {
    const users = await User.find();
    res.json(users);
};
```

<br>

## REST API - Authentication and Authorization

85. What are authentication and authorization?

**Answer:**
Authentication and authorization are two key security concepts:

**Authentication (AuthN):**
- Verifies who the user is
- Handles login/signup
- Checks credentials
- Answers "Who are you?"

**Authorization (AuthZ):**
- Determines what resources a user can access
- Manages permissions
- Controls access levels
- Answers "What can you do?"

Example:
```javascript
// Authentication middleware
const authenticate = async (req, res, next) => {
    const token = req.headers.authorization;
    if (!token) return res.status(401).json({ error: 'Not authenticated' });
    next();
};

// Authorization middleware
const authorize = role => (req, res, next) => {
    if (req.user.role !== role) {
        return res.status(403).json({ error: 'Not authorized' });
    }
    next();
};
```

<br>

86. What are the types of authentication in Node?

**Answer:**
Common authentication types in Node.js:

1. **Basic Authentication**
2. **Session-based Authentication**
3. **Token-based Authentication (JWT)**
4. **OAuth/OAuth2**
5. **API Key Authentication**
6. **Passport.js Strategies**

Example implementations:
```javascript
// Basic Auth
const basicAuth = require('basic-auth');
app.use((req, res, next) => {
    const user = basicAuth(req);
    if (!user) return res.status(401).end();
    next();
});

// JWT Auth
const jwt = require('jsonwebtoken');
app.use((req, res, next) => {
    const token = req.headers.authorization;
    try {
        const decoded = jwt.verify(token, 'secret');
        req.user = decoded;
        next();
    } catch (err) {
        res.status(401).json({ error: 'Invalid token' });
    }
});
```

<br>

87. What is basic authentication?

**Answer:**
Basic authentication is a simple authentication scheme where credentials are sent in the HTTP header as base64 encoded string.

```javascript
// Basic auth implementation
const express = require('express');
const app = express();

function basicAuth(req, res, next) {
    // Get auth header
    const authHeader = req.headers.authorization;
    
    if (!authHeader) {
        res.setHeader('WWW-Authenticate', 'Basic');
        return res.status(401).json({ message: 'Authentication required' });
    }

    // Parse auth header
    const auth = Buffer.from(authHeader.split(' ')[1], 'base64')
        .toString()
        .split(':');
    const user = auth[0];
    const pass = auth[1];

    if (user === 'admin' && pass === 'password') {
        next();
    } else {
        res.status(401).json({ message: 'Invalid credentials' });
    }
}

app.use(basicAuth);
```

<br>

88. What are the security risks associated with storing passwords as plain text in Node.js?

**Answer:**
Storing plain text passwords poses several risks:
1. **Data Breaches:** If database is compromised, all passwords are exposed
2. **Internal Threats:** System administrators can see user passwords
3. **Legal Issues:** Violates data protection regulations
4. **Cross-System Vulnerabilities:** Users often reuse passwords

Solutions:
```javascript
// NEVER DO THIS
const user = {
    email: 'user@example.com',
    password: 'plaintext' // UNSAFE!
};

// INSTEAD, USE HASHING
const bcrypt = require('bcrypt');
const hashedPassword = await bcrypt.hash('password', 10);
```

<br>

89. What is the role of hashing and salt in securing passwords?

**Answer:**
**Hashing:** One-way function that converts password to fixed-length string
**Salt:** Random data added to password before hashing

Benefits:
1. Hashing is one-way (can't be reversed)
2. Salt prevents rainbow table attacks
3. Same password + different salt = different hash

```javascript
const bcrypt = require('bcrypt');

async function hashPassword(password) {
    const salt = await bcrypt.genSalt(10);
    const hash = await bcrypt.hash(password, salt);
    return hash;
}

// bcrypt combines salt and hash
const hashedPassword = await bcrypt.hash('password', 10);
// Salt is automatically generated and stored with hash
```

<br>

90. How can we create hash passwords in Node.js?

**Answer:**
Using bcrypt for password hashing:

```javascript
const bcrypt = require('bcrypt');

// Hash password
async function hashPassword(password) {
    try {
        const salt = await bcrypt.genSalt(10);
        const hash = await bcrypt.hash(password, salt);
        return hash;
    } catch (error) {
        throw new Error('Error hashing password');
    }
}

// Verify password
async function verifyPassword(password, hashedPassword) {
    try {
        const isValid = await bcrypt.compare(password, hashedPassword);
        return isValid;
    } catch (error) {
        throw new Error('Error verifying password');
    }
}

// Usage
async function signup(email, password) {
    const hashedPassword = await hashPassword(password);
    // Save to database
    return { email, hashedPassword };
}
```

<br>

91. What is API key authentication?

**Answer:**
API key authentication uses a unique key to identify and authenticate API requests.

```javascript
// API key middleware
function validateApiKey(req, res, next) {
    const apiKey = req.headers['x-api-key'];
    
    if (!apiKey) {
        return res.status(401).json({
            error: 'API key missing'
        });
    }
    
    // Check if API key is valid
    if (apiKey === process.env.API_KEY) {
        next();
    } else {
        res.status(401).json({
            error: 'Invalid API key'
        });
    }
}

// Usage
app.use('/api', validateApiKey);
```

<br>

92. What is token-based authentication and JWT authentication?

**Answer:**
Token-based authentication uses tokens (like JWT) to maintain user sessions.

```javascript
const jwt = require('jsonwebtoken');

// Create JWT token
function generateToken(user) {
    return jwt.sign(
        { id: user.id, email: user.email },
        process.env.JWT_SECRET,
        { expiresIn: '24h' }
    );
}

// Verify JWT token
function verifyToken(req, res, next) {
    const token = req.headers.authorization?.split(' ')[1];
    
    if (!token) {
        return res.status(401).json({ error: 'Token required' });
    }
    
    try {
        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        req.user = decoded;
        next();
    } catch (error) {
        res.status(401).json({ error: 'Invalid token' });
    }
}

// Usage
app.post('/login', async (req, res) => {
    // Verify credentials
    const token = generateToken(user);
    res.json({ token });
});

app.get('/protected', verifyToken, (req, res) => {
    res.json({ data: 'Protected data' });
});
```

<br>

93. What are the parts of the JWT token?

**Answer:**
JWT token consists of three parts:
1. **Header:** Algorithm & token type
2. **Payload:** Data (claims)
3. **Signature:** Verification part

```javascript
// Header example
{
    "alg": "HS256",
    "typ": "JWT"
}

// Payload example
{
    "sub": "1234567890",
    "name": "John Doe",
    "iat": 1516239022
}

// JWT creation
const jwt = require('jsonwebtoken');
const token = jwt.sign(
    { userId: user.id },    // payload
    'secret-key',          // secret
    { 
        algorithm: 'HS256',  // header
        expiresIn: '1h'     // expiration
    }
);
```

<br>

94. Where does the JWT token reside in the request?

**Answer:**
JWT tokens are typically sent in:
1. **Authorization header** (most common)
2. **Query parameters**
3. **Request body**
4. **Cookies**

```javascript
// Sending token in header
fetch('/api/data', {
    headers: {
        'Authorization': 'Bearer ' + token
    }
});

// Reading token from header
app.use((req, res, next) => {
    const authHeader = req.headers.authorization;
    if (authHeader) {
        const token = authHeader.split(' ')[1];
        // Verify token
    }
    next();
});

// Reading from query parameter
app.get('/api/data', (req, res) => {
    const token = req.query.token;
});
```

<br>

## Random Topics - Error Handling and Debugging

95. What is error handling? In how many ways can you implement error handling in Node applications?

**Answer:**
Error handling in Node.js manages and responds to errors appropriately. Implementation methods:

1. **try-catch (Synchronous):**
```javascript
try {
    const result = riskyOperation();
} catch (error) {
    console.error('Error:', error);
}
```

2. **Promises (.catch):**
```javascript
asyncOperation()
    .then(result => {})
    .catch(error => console.error(error));
```

3. **Async/Await with try-catch:**
```javascript
async function handleOperation() {
    try {
        await asyncOperation();
    } catch (error) {
        console.error(error);
    }
}
```

4. **Error-First Callbacks:**
```javascript
function operation(callback) {
    fs.readFile('file.txt', (err, data) => {
        if (err) return callback(err);
        callback(null, data);
    });
}
```

5. **Global Error Handler:**
```javascript
process.on('uncaughtException', (err) => {
    console.error('Uncaught Exception:', err);
    process.exit(1);
});

// For Express
app.use((err, req, res, next) => {
    console.error(err.stack);
    res.status(500).json({ error: 'Something broke!' });
});
```

<br>

96. How to handle errors in synchronous operations using try-catch-finally?

**Answer:**
The try-catch-finally block handles synchronous errors:

```javascript
function divideNumbers(a, b) {
    try {
        if (b === 0) {
            throw new Error('Cannot divide by zero');
        }
        return a / b;
    } catch (error) {
        console.error('Error:', error.message);
        return null;
    } finally {
        console.log('Operation completed');
    }
}
```

<br>

97. What is error-first callbacks?

**Answer:**
Error-first callbacks are a Node.js pattern where the first parameter of a callback is reserved for an error:

```javascript
// Error-first callback pattern
function readFile(path, callback) {
    fs.readFile(path, 'utf8', (err, data) => {
        if (err) {
            return callback(err); // Error case
        }
        callback(null, data); // Success case
    });
}

// Usage
readFile('file.txt', (err, data) => {
    if (err) {
        console.error('Error:', err);
        return;
    }
    console.log('Data:', data);
});
```

<br>

98. How to handle errors using promises?

**Answer:**
Promises have built-in error handling using .catch():

```javascript
function fetchUser(id) {
    return new Promise((resolve, reject) => {
        if (!id) {
            reject(new Error('ID required'));
        }
        // Simulated database query
        setTimeout(() => {
            resolve({ id, name: 'John' });
        }, 1000);
    });
}

// Using promises
fetchUser(1)
    .then(user => console.log(user))
    .catch(error => console.error(error))
    .finally(() => console.log('Operation complete'));
```

<br>

99. How to handle errors using async/await?

**Answer:**
Async/await uses try-catch for error handling:

```javascript
async function getUserData(id) {
    try {
        const user = await fetchUser(id);
        const posts = await fetchUserPosts(user.id);
        return { user, posts };
    } catch (error) {
        console.error('Error fetching user data:', error);
        throw error; // Re-throw or handle appropriately
    }
}

// Using async function
async function main() {
    try {
        const data = await getUserData(1);
        console.log(data);
    } catch (error) {
        console.error(error);
    }
}
```

<br>

100. How can you debug a Node.js application?

**Answer:**
Several ways to debug Node.js applications:

1. **Console Methods:**
```javascript
console.log('Debug info');
console.error('Error info');
console.trace('Stack trace');
```

2. **Debugger Statement:**
```javascript
function calc(x) {
    debugger; // Code stops here when running with inspect
    return x * 2;
}
```

3. **Node Inspector:**
```bash
node --inspect app.js
# Then open Chrome DevTools
```

4. **VS Code Debugging:**
```json
// launch.json
{
    "type": "node",
    "request": "launch",
    "name": "Debug Program",
    "program": "${workspaceFolder}/app.js"
}
```

5. **Error Stack Traces:**
```javascript
Error.captureStackTrace(error, constructor);
```

<br>

## MongoDB

101. What is MongoDB?

**Answer:**
MongoDB is a NoSQL database that stores data in flexible, JSON-like documents. It provides:
- Document-oriented storage
- High performance
- High availability
- Easy scalability
- Rich query language
- Support for dynamic schemas

<br>

102. SQL (RDBMS) vs NoSQL?

**Answer:**
Key differences:
- **Schema:**
  - SQL: Fixed schema (predefined)
  - NoSQL: Dynamic schema (flexible)

- **Relations:**
  - SQL: Tables with relationships (foreign keys)
  - NoSQL: Document embedding or references

- **Data Structure:**
  - SQL: Tables and rows
  - NoSQL: Collections and documents

- **Scaling:**
  - SQL: Vertical scaling (better hardware)
  - NoSQL: Horizontal scaling (more servers)

<br>

103. When to use RDBMS and NoSQL?

**Answer:**
Use RDBMS when:
- Need complex queries
- Strict data consistency (ACID)
- Fixed schema requirements
- Transactions are critical
- Relationships are complex

Use NoSQL when:
- Need high scalability
- Handle large volumes of data
- Flexible schema needed
- Real-time data processing
- Simple queries suffice
- Rapid development needed

<br>

104. What is a document and collection in NoSQL?

**Answer:**
- **Document:** A JSON-like data structure that stores data. Example:
```javascript
{
    "_id": ObjectId("5f7b1b9b9d3b3c1b3c9b3b3c"),
    "name": "John",
    "age": 30,
    "email": "john@example.com",
    "address": {
        "street": "123 Main St",
        "city": "Boston"
    }
}
```

- **Collection:** Group of documents (similar to SQL tables)
```javascript
// Users collection operations
db.users.insertOne({...})  // Insert document
db.users.find()            // Query collection
```

<br>

105. CRUD operation in DB

**Answer:**
```javascript
// CREATE
db.users.insertOne({
    name: "John",
    age: 30
});

// READ
db.users.find({ age: { $gt: 25 } });  // Find all
db.users.findOne({ name: "John" });   // Find one

// UPDATE
db.users.updateOne(
    { name: "John" },
    { $set: { age: 31 } }
);

// DELETE
db.users.deleteOne({ name: "John" });
db.users.deleteMany({ age: { $lt: 18 } });
```

<br>

106. How do we connect MongoDB server from Node.js application - native driver and using Mongoose?

**Answer:**
**Native Driver:**
```javascript
const { MongoClient } = require('mongodb');

// Using callbacks
MongoClient.connect('mongodb://localhost:27017/mydb', (err, client) => {
    const db = client.db('mydb');
    // Use db here
});

// Using async/await
async function connect() {
    const client = await MongoClient.connect('mongodb://localhost:27017/mydb');
    const db = client.db('mydb');
    return db;
}
```

**Mongoose:**
```javascript
const mongoose = require('mongoose');

// Using Promises
mongoose.connect('mongodb://localhost:27017/mydb', {
    useNewUrlParser: true,
    useUnifiedTopology: true
}).then(() => console.log('Connected'))
  .catch(err => console.error('Error:', err));

// Using async/await
async function connectDB() {
    try {
        await mongoose.connect('mongodb://localhost:27017/mydb');
        console.log('Connected to MongoDB');
    } catch (err) {
        console.error('Connection error:', err);
    }
}
```

<br>

107. What are query operators?

**Answer:**
MongoDB query operators allow complex queries. Main categories:

1. **Comparison:**
```javascript
$eq  - Equal
$gt  - Greater than
$gte - Greater than or equal
$lt  - Less than
$lte - Less than or equal
$ne  - Not equal
$in  - In array
$nin - Not in array

// Examples
db.users.find({ age: { $gt: 25 } });
db.products.find({ price: { $lte: 100 } });
```

2. **Logical:**
```javascript
$and - Match all conditions
$or  - Match any condition
$not - Negate condition
$nor - Match none

// Example
db.users.find({
    $and: [
        { age: { $gt: 20 } },
        { status: "active" }
    ]
});
```

<br>

108. What is projection in MongoDB, and what is population in MongoDB?

**Answer:**
**Projection:** Selects specific fields to return
```javascript
// Only return name and age (1 = include, 0 = exclude)
db.users.find({}, { name: 1, age: 1, _id: 0 });
```

**Population:** References documents in other collections (like SQL JOIN)
```javascript
// Define schemas with references
const UserSchema = new Schema({
    name: String,
    posts: [{ type: Schema.Types.ObjectId, ref: 'Post' }]
});

// Populate references
const user = await User
    .findOne({ name: 'John' })
    .populate('posts')
    .exec();
```

<br>

109. What are indexes in MongoDB? How does indexing make data retrieval faster?

**Answer:**
Indexes are special data structures that store a small portion of data in an easily traversable form.

```javascript
// Create single index
db.users.createIndex({ email: 1 });  // 1 ascending, -1 descending

// Create compound index
db.users.createIndex({ name: 1, age: -1 });

// Create unique index
db.users.createIndex({ email: 1 }, { unique: true });
```

Benefits:
- Faster query execution
- Improved sort operations
- Unique constraints enforcement
- Reduced disk I/O
- Better query performance

<br>

110. What is Mongoose? What are its advantages?

**Answer:**
Mongoose is an Object Data Modeling (ODM) library for MongoDB and Node.js.

Advantages:
- Schema validation
- Type casting
- Query building
- Business logic hooks (middleware)
- Virtual properties
- Model validation
- Population (references)
- Middleware support
- Plugin architecture

<br>

111. What is the role of schema?

**Answer:**
Schema defines the structure and validation rules for documents:
```javascript
const UserSchema = new mongoose.Schema({
    name: { 
        type: String,
        required: true,
        trim: true
    },
    email: {
        type: String,
        required: true,
        unique: true,
        lowercase: true
    },
    age: {
        type: Number,
        min: 0,
        max: 120
    },
    createdAt: {
        type: Date,
        default: Date.now
    },
    status: {
        type: String,
        enum: ['active', 'inactive'],
        default: 'active'
    }
});
```

<br>

112. What is a model?

**Answer:**
A model is a constructor compiled from Schema definitions:
```javascript
// Define model
const User = mongoose.model('User', UserSchema);

// Create instance
const user = new User({
    name: 'John Doe',
    email: 'john@example.com',
    age: 30
});

// Save to database
await user.save();

// Query using model
const users = await User.find({ age: { $gt: 25 } });
const john = await User.findOne({ email: 'john@example.com' });
```

Models provide an interface to:
- Create documents
- Query for documents
- Update documents
- Delete documents
- Define instance methods
- Define static methods

<br>

---

Feel free to add more questions and notes as you continue your preparation!
