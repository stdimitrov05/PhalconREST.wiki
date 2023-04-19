# PhalconREST with Docker Compose and Reverse Proxy
PhalconREST is an empty project for building RESTful APIs using the Phalcon PHP framework. In this setup, we will be using Docker Compose to run the application and its dependencies in isolated containers. Additionally, we will be setting up a reverse proxy with Nginx and configuring the etc/hosts file to simulate a production environment. This project is intended to be used as a starting point for building custom APIs.

# Getting Started
To use PhalconREST with Docker Compose and Reverse Proxy, you should have Docker and Docker Compose installed on your system. You can download the latest versions of Docker and Docker Compose from their official websites: https://www.docker.com/ and https://docs.docker.com/compose/.

To get started with PhalconREST with Docker Compose and Reverse Proxy, follow these steps:

* Clone the PhalconREST repository: git clone https://github.com/stdimitrov05/PhalconREST.git
* Change directory to the project root: cd PhalconREST
* Edit the etc/hosts file and add the following line: 127.0.0.1 api.example.com
* Generate self-signed SSL certificates with OpenSSL: openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout etc/ssl/private/api.example.com.key -out etc/ssl/certs/api.example.com.crt
* Build and start the application and its dependencies: docker-compose up -d
* Access the API at http://api.example.com/

# Project Structure
The PhalconREST project has the same structure as in the non-Docker setup:

* Controllers/ - Contains the controller classes for handling API requests
* Middleware/ - Contains the middleware classes for handling input validation and other request processing
* Models/ - Contains the model classes for accessing the database
* Services/ - Contains the service classes for handling business logic and interacting with other APIs or services
* Exceptions/ - Contains custom exception classes for handling errors in the API
* Lib/ - Custom library folder 
* Validation/ - Validations files for user responses 
