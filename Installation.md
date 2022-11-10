# Installation

Before installing, check out the [requirements](https://github.com/yungifez/skuul/wiki/Requirements)

There are currently two ways to install this project, they are
1. [Using composer for installation](#using-composer-for-installation)
1. [Using Git For Installation](#using-git-for-installation)

## Using Composer for installation
This makes use of [composer](https://getcomposer.org) and is the preferred method of installation, to install using composer,
- Using the composer create-project command, create a new Skuul project. Note folder-name is the name of the folder you want to install the project at.
``` shell
composer create-project yungifez/skuul --keep-vcs folder-name
``` 
Note, the --keep-vcs is very important for updates
-Switch to the newly created project
``` shell
cd folder-name
``` 

## Using git for installation
This uses git and is the preferred method of installation
At the directory where you want this project, follow the following steps
- Clone the project
``` shell
git clone https://github.com/yungifez/skuul.git .
``` 
- Checkout to the latest stable version
``` shell
git checkout latest
``` 
- Install all composer dependancies
``` shell
git checkout latest
```

# Setup
- To fast track part of the set up process, you could use the command below to take you through setup or you could do it manually
``` shell 
php artisan skuul:init
``` 
It would prompt you for credentials like application name and database credentials so get those ready beforehand.

- Other Configuration can be made in the env file example setting up your mail smtp settings and setting the path where you would store your logo.

## Manual setup
* Copy .env.example file into .env file and configure based on your environment
```shell
cp .env.example .env
```
* Generate encryption key
```shell
php artisan key:generate
```
* Migrate the database
```shell
php artisan migrate
```
* Seed database 
    
    This depends on your development environment
    - For production ithat is in your live server
        ```shell
        php artisan db:seed --class RunInProductionSeeder
        ```
    - For testing or local development purposes
        ```shell
        php artisan db:seed
        ```
* Seed database to populate countries (takes approximately 10 minutes)
```shell
php artisan db:seed --class=WorldSeeder
```
## other things to setup
* Set application logo by adding it in the public img folder and edit the .env logo path appropriately
* Store favicon in path public/favicons/, the file should be called favicon.ico
* in the .env file, provide your Mail SMTP settings to allow the application send mail