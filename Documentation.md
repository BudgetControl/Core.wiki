# Installation guide
## Requirment
php version >= 8.2

###Installations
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