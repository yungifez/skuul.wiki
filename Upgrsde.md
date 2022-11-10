# Upgrading to newer versions

To update to the latest version, first and foremost, BACKUP YOUR DATABASE, THIS IS EXTREMELY IMPORTANT.

Next disclaimer, look at the first disclaimer.

Now that you have BACKED UP YOUR DATABASE (yes I would keep stressing it), updating to the latest version should normally be straight forward with a few commands

- Get the latest version
``` shell
git fetch --all --tags && git checkout $(git tag --contains | tail -1) && echo Updated codebase to  $(git tag --contains | tail -1)
``` 
- Do a composer install
``` shell
composer install
``` 
- Migrate database
``` shell
php artisan migrate
``` 
- Seed database
``` shell
php artisan db:seed --class RunInProductionSeeder
``` 
If specific actions are to be taken prior to the above, they would be mentioned below I hope, check for your current version and follow the steps outlined for that version and all versions until you get to the latest.
 
# Upgrading to v1.2.0
in your env file, add

MAIL_REPLY_ADDRESS="${MAIL_FROM}"

MAIL_REPLY_NAME="${APP_NAME}"

This is the reply email and name, so replace with your reply to email eg if your reply to email is _reply@example.com_ and the reply to name is _Example_.

MAIL_REPLY_ADDRESS="reply@example.com"

MAIL_REPLY_NAME="Example"

