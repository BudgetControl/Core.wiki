# Installation guide
## Requirment
php version >= 8.2

### Installations
* Clone the repository on your computer with the command git clone git@github.com:BudgetControl/Core.git.
* Enter the repository directory with the command cd Core.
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

### Usage
* Make migration DB docker exec budgetcontrol-core php artisan migrate --seed

# Enviroment variable configurations
* APP_ENV=dev if DEV activate some example data, if PROD activate a mandatory seed data
* APP_DEBUG=true activate a log verbosity
* APP_DISABLE_AUTH=true disable the auth token middleware
* CACHE_DRIVER=file setting for determinate the cache system type 
* LANG=it setup the BE language 