QUS 1 What is a RESTful API4

ANS

A RESTful API is a web service that lets applications communicate using standard HTTP methods (GET, POST, PUT, DELETE) to access and manage data, usually in JSON format.

QUS 2 Explain the concept of API specificationM

ANS

Method	Endpoint	Purpose	Request Body	Response
GET	/users/5	Get user by ID	None	User details (JSON)
An API specification is a guide/manual that describes exactly how to interact with an API.

QUS 3 What is Flask, and why is it popular for building APIs4

ANS

Flask = A simple Python tool to quickly create APIs and web apps with full control and flexibility.

QUS 4 What is routing in Flask4

ANS

Routing in Flask is the process of defining URL paths and connecting them to functions that run when someone visits that URL.

Routing tells Flask which URL triggers which action in your web application or API.

QUS 5 How do you create a simple Flask application

ANS

To create a simple Flask app, you install Flask, create an app file with a route, and then run it.

QUS 6 What are HTTP methods used in RESTful APIs4

ANS

Method	Purpose
GET	Retrieve data from server
POST	Create new data on server
PUT	Update/replace existing data
PATCH	Partially update existing data
DELETE	Remove data from server
QUS 7 What is the purpose of the @app.route() decorator in Flask4

ANS

It tells Flask which function should run when a user visits a particular URL route.

QUS 8 What is the difference between GET and POST HTTP methods

ANS

GET	POST
Used to retrieve data	Used to send/create data
Data is sent in URL (query parameters)	Data is sent in request body
Less secure (visible in URL)	More secure for sensitive data
Generally idempotent (same result every time)	May change data on server
Suitable for reading/fetching info	Suitable for creating/submitting info
To handle errors in Flask APIs, you define error handlers that return proper messages and status codes when something goes wrong.

You create custom error handler functions that:

Catch specific errors (like 404, 500)

Return a JSON response and HTTP status code

Error handling in Flask means defining custom responses for errors so the API returns clear and consistent error messages.

QUS 9 How do you handle errors in Flask APIs

ANS

Method	When to Use
try-except	Handling small, specific errors
@errorhandler	Standard error responses across API
Custom errors	When you want fully structured error reporting
Logging	Debugging & monitoring in production
QUS 10 How do you connect Flask to a SQL database

ANS

Database	Example Connection URI
SQLite	sqlite:///mydb.db
MySQL	mysql+pymysql://username:password@localhost/dbname
PostgreSQL	postgresql://user:password@localhost/dbname
QUS 11 What is the role of Flask-SQLAlchemy

ANS

Function	Description
ORM (Object Relational Mapper)	Converts Python classes into database tables and Python objects into database rows
Simplifies SQL Queries	Instead of writing raw SQL, you interact with the database using Python methods
Handles Database Connections	Manages opening/closing of database sessions automatically
Model Management	Allows defining models with attributes that become columns in a database
Migration Support	Works well with tools like Flask-Migrate for schema updates
Security & Clean Code	Avoids SQL injection and keeps code readable and maintainable
Flask-SQLAlchemy makes database work easier, safer, and more organized by allowing developers to interact with SQL databases using Python objects instead of raw SQL code.

QUS 12 What are Flask blueprints, and how are they useful

ans

A Blueprint is like a mini-application within your Flask app. Instead of putting all routes in a single app.py, you create multiple files, each handling specific functionality — such as user authentication, admin pages, API endpoints, etc.

Benefit	Explanation
✅ Better project structure	Keeps code clean and organized
✅ Reusability	You can reuse blueprints across multiple projects
✅ Easy collaboration	Multiple developers can work on different modules
✅ Modular development	Divide app features (e.g., auth, user, product)
✅ Cleaner routing	Routes stay grouped by functionality
Blueprints allow you to break your Flask application into smaller, modular components that are easier to build, maintain, and scale.

qus 13 What is the purpose of Flask's request object

ans

The Flask request object is used to access incoming client data sent to the server in an HTTP request.

What you can access	Example
Form data	request.form['username']
JSON payload	request.get_json()
URL query parameters	request.args.get('id')
HTTP method used	request.method
Uploaded files	request.files['file']
Headers (Auth tokens etc.)	request.headers.get('Authorization')
Client IP address	request.remote_addr
The Flask request object allows you to retrieve and work with data sent from the client (browser, mobile app, API client) to the server.

qus 14 How do you create a RESTful API endpoint using Flask

ans

Line	Purpose
@app.route()	Defines a URL that clients can call
methods=['GET', 'POST']	Defines the HTTP method for the endpoint
request.get_json()	Reads JSON payload from client
jsonify()	Converts Python data → JSON response
200, 201	HTTP status codes
app.run()	Starts the Flask server
A RESTful API endpoint in Flask is created using @app.route() with HTTP methods and returns a JSON response.

qus 15 What is the purpose of Flask's jsonify() function

ans

The purpose of Flask’s jsonify() function is to convert Python data (like dictionaries or lists) into a JSON response that can be sent back to the client in a RESTful API.

Feature	Benefit
Converts Python → JSON	API clients understand JSON format
Sets correct Content-Type header	Automatically sets application/json
Handles Unicode and special characters safely	No manual JSON formatting needed
Provides valid API responses	Ensures consistent and structured output
jsonify() is used to return JSON-formatted responses from Flask APIs with correct headers and structure.

qus 16 Explain Flask’s url_for() functionM

ans

Benefit	Explanation
✅ Avoids hard-coded URLs	If the route changes, URLs update automatically
✅ Works with Blueprints	Helps organize routes in larger apps
✅ Supports query parameters	Easy to pass values dynamically
✅ Prevents broken links	Safer and cleaner code
url_for() generates URLs dynamically based on the route function name, making Flask apps more flexible, maintainable, and error-free.

qus 17 How does Flask handle static files (CSS, JavaScript, etc.)

ans

Flask handles static files (like CSS, JavaScript, images) using a special folder called static/. Flask automatically serves files from this folder without requiring custom routes.

Flask automatically serves static files from the static/ folder, and they are included in pages using url_for('static', filename='...').

qus 18 What is an API specification, and how does it help in building a Flask AP

ans

What	Example
Endpoints (URLs)	/api/users
HTTP Methods	GET, POST, PUT, DELETE
Input format	JSON body, query params
Response structure	JSON output with fields
Status codes	200, 404, 400, 500
Authentication rules	JWT token, API key
Error messages	Standard error formats
Benefit	Why it helps
✅ Clear blueprint	You know what endpoints to build
✅ Frontend & backend can work in parallel	UI team doesn't have to wait for API code
✅ Avoids misunderstandings	Everyone agrees on input/output upfront
✅ Easier testing	Automated tools can test API from spec
✅ Documentation	Helps developers understand how to use the API
✅ Maintainability	Future updates become easier
Endpoint	Method	Description	Request Body	Response
/api/users	POST	Create user	{ "name": "Sam" }	201 Created
/api/users/<id>	GET	Get user by ID	None	{ "id": 1, "name": "Sam" }
An API specification acts like a blueprint for building APIs. It helps ensure communication between the client and server is standardized, clear, and predictable.

qus 19 What are HTTP status codes, and why are they important in a Flask API

ans

HTTP status codes are numeric codes that a server sends back to a client (browser, mobile app, API client) to indicate the result of the request. They help communicate whether the request was successful, failed, or needs more action.

Reason	Benefit
✅ Clear communication	Client immediately knows what happened
✅ Standardized meaning	Every developer understands the result
✅ Helps error handling	Clients can react properly (e.g., show error message, retry)
✅ Better debugging	Easier to identify issues in API response
✅ Required for good RESTful design	Makes API professional & reliable
Code	Meaning	Use Case
200 OK	Success	GET request successful
201 Created	Resource created	POST creates new record
400 Bad Request	Wrong request data	Missing/invalid inputs
401 Unauthorized	Not logged in	Token missing/invalid
403 Forbidden	Access restricted	User not allowed
404 Not Found	Resource doesn’t exist	Invalid URL or ID
500 Internal Server Error	Server crashed or bug	Unexpected error
HTTP status codes tell the client how the API handled its request and ensure a clear and reliable communication standard in Flask APIs.

qus 20 How do you handle POST requests in Flask

ans

Handling POST requests in Flask involves: ✅ Allowing the route to accept POST method ✅ Reading data sent by the client (form or JSON) ✅ Returning a proper response

To handle POST requests in Flask, allow methods=['POST'], use request to read the data, and return a JSON or text response.

qus 21 How would you secure a Flask API

ans

Securing a Flask API means protecting it against unauthorized access, data attacks, and misuse. Below are the essential techniques you should apply:

Security Feature	Why It Matters
Authentication	Stops unauthorized access
Input validation	Prevents SQL injection & attacks
HTTPS	Protects data in transit
Error handling	Avoids information leaks
Rate limiting	Prevents DDoS/abuse
CORS restrictions	Prevents cross-site hacks
Secure secrets	Protects sensitive info
Monitoring	Detects attacks early
To secure a Flask API, you should implement authentication (like JWT), validate inputs, use HTTPS, restrict CORS, enable rate limiting, hide internal errors, and securely manage configuration.

qus 22 What is the significance of the Flask-RESTful extension

ans

Feature	Why it matters
Simplifies API development	Less code to handle routes, status codes, and JSON responses
Resource-based routing	Treats API endpoints as logical “resources” (e.g., User, Product)
Automatic JSON handling	No need to manually use jsonify()
Built-in request parsing	Validate and extract inputs easily
Cleaner, organized code	Separation of concerns: each resource in its own class
Supports common REST patterns	GET, POST, PUT, DELETE methods in a structured way
Flask-RESTful provides tools that make building REST APIs in Flask more structured, maintainable, and efficient.

qus 23 What is the role of Flask’s session object

ans

Feature	Explanation
Purpose	Keeps track of user data (like login status, preferences) between requests
Storage	Data is stored on the client side inside a secure cookie
Security	Flask uses a SECRET_KEY to cryptographically sign session cookies to prevent tampering
Type	It behaves like a Python dictionary
Flask’s session object helps maintain user-specific data securely across requests by storing it in encrypted cookies

qus 1 How do you create a basic Flask application


[ ]
from flask import Flask

app = Flask(__name__)

@app.route('/')
def home():
    return "Hello, Flask! Welcome to my first app."

if __name__ == '__main__':
    app.run(debug=True)

 * Serving Flask app '__main__'
 * Debug mode: on
INFO:werkzeug:WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on http://127.0.0.1:5000
INFO:werkzeug:Press CTRL+C to quit
INFO:werkzeug: * Restarting with watchdog (inotify)
qus 2 How do you serve static files like images or CSS in Flask


[ ]
