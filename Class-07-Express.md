# Middleware Functions 
Are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. These functions are used to modify req and res objects for tasks like parsing request bodies, adding response headers, etc.

# Router
Express 4.0 comes with the new Router. Router is like a mini express application. It doesn't bring in views or settings, but provides us with the routing APIs like .use, .get, .param, and route.

## route.use()
Route.use() is used to define middleware. This will now be applied to all of the requests that come into our application for this instance of Router.

## route.param()
This creates middleware that will run for a certain route parameter. Route middleware for parameters can be used to validate data coming to your application. 

# Route Middleware
Route middleware in Express is a way to do something before a request is processed. This could be things like checking if a user is authenticated, logging data for analytics, or anything else we'd like to do before we actually spit out information to our user.

# Resources
[Express JS - Middleware](https://www.tutorialspoint.com/expressjs/expressjs_middleware.htm)
[Express JS Fundamentals - 6 - Middleware Explained](https://www.youtube.com/watch?v=9HOem0amlyg)
[Using the new Express.JS Router](https://scotch.io/tutorials/learn-to-use-the-new-router-in-expressjs-4)