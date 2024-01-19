# Installation guide
## Requirment
php version >= 8.2

### Installations
* Clone the repository on your computer with the command git clone git@github.com:BudgetControl/Core.git.
* Enter the repository directory with the command cd Core.
* checkout on the last stable version branch for dev environment
* Copy file .env.example on .env 
* Creation of the dockerfile container
   docker-compose -f docker-compose.yml -f docker-compose.dev.yml up -d
* Wait composer install into docker container are finished
* Restart apache
   docker exec budgetcontrol-core service apache2 restart
* Generate cache file
   docker exec budgetcontrol-core php artisan config:cache
* Make migrations
   docker exec budgetcontrol-core php artisan migrate --seed
* Enjoy
   insert url http://localhost:3000/ ( api/incoming )

"budgetcontrol-proxy" is not mandatory for dev installation

### Usage
* Make migration DB docker exec budgetcontrol-core php artisan migrate --seed

# Enviroment variable configurations
* APP_ENV=dev if DEV activate some example data, if PROD activate a mandatory seed data
* APP_DEBUG=true activate a log verbosity
* APP_DISABLE_AUTH=true disable the auth token middleware
* CACHE_DRIVER=file setting for determinate the cache system type 
* LANG=it setup the BE language 

# Infrastructure
This document provides an overview of the infrastructure supporting Budgetcontrol. The system is built using the Laravel PHP framework, utilizing Apache as the web server, MySQL as the relational database, Redis as an in-memory data store, and Nginx as a reverse proxy.

## Components
### 1. Laravel (PHP Framework)
Budgetcontrol is developed using the Laravel PHP framework. Laravel is known for its elegant syntax, developer-friendly features, and robust set of tools.

### 2. Apache (Web Server)
The web server responsible for serving the PHP application is Apache. Apache is a widely-used and reliable web server that provides support for PHP, making it suitable for hosting dynamic web applications.

### 3. MySQL (Relational Database)
The application relies on MySQL as the relational database management system. MySQL is used to store and manage structured data, ensuring data integrity and providing efficient querying capabilities.

### 4. Redis (In-Memory Data Store)
Redis is employed as an in-memory data store to enhance performance by caching frequently accessed data and supporting features such as session management and queueing within the application.

### 5. Nginx (Reverse Proxy)
Nginx acts as a reverse proxy server, handling client requests and distributing them to the appropriate backend services. It enhances security, load balancing, and helps in optimizing the overall performance of the application.

## Development Environment
### 1. Mailhog System
For the development environment, [Your Application Name] uses Mailhog to capture and view outgoing emails. Mailhog is a testing tool that allows developers to inspect and debug emails sent from the application in a local environment.

### 2. Certbot
Certbot is utilized for obtaining and renewing SSL/TLS certificates. It ensures secure communication between the application and its users, encrypting data in transit.
[Documentation](https://eff-certbot.readthedocs.io/en/latest/)