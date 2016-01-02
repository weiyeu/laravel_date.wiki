# Step to install laravel_date in your local machine:
1. clone laravel_date into your local dir
2. run cmd: composer install
3. run cmd: composer update
4. if shows 'Whoops, looks like something went wrong.' ,look up the 'APP_KEY' in .env is set or not, if not, use cmd:php artisan key:generate
4. if shows 'Maximum function nesting level of '100' reached, aborting!' make sure 'xdebug.max_nesting_level = xxx' is appropriate set in php.ini
5. done!
