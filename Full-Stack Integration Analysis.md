# CORS Explained:

A CORS error is when a web application and its client are runing in different repositries or different host. In a MERN stack setup during development, the fromtend app often runs on http://localhost:3000 while the backend runs on a different one.for that reason the browser blocks the request by default for security reasons unless the server explicitly allows it.

CORS exists to prevent unknown websites from making unauthorized requests. The error happens not because the server cannot handle the request, but because the browser refuses to accept the response without proper CORS headers.

So to prevent this CORS error to occur we use the cors middleware in Express By enabling CORS on the backend it is basicly just enabling the frontend url, the server tells the browser that cross-origin requests are permitted.

# Environment Management:
Hardcoding API URLs directly into frontend code is considered bad practice because it exposes sensitive data into github. If the API URL changes developers for exapmle the developers need to change the source code all over again otherwise they would need to change only the environment varible only.

# Data Fetching Trade-offs

Fetch API and the axios library can be used to make HTTP requests, but they involve trade-offs. The fetch API is built into the browser and don't need any dependencies. but, it requires more code for tasks like error handling and JSON transformation.

otherwise Axios, provides a cleaner syntax, automatic JSON transformation, good error handling, and support for request/response interceptors. but it needs external dependencies. For larger applications, axios is usually preferred , while fetch may be good for smaller apps.