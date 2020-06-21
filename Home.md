### **Activity log**

This is an open source laravel project that you can use to monitor whatever post activity a user create on your project <br>
it saves the user
* device
* platform
* browser
* IP address
* user auth id
* user auth email
* user activity

in your laravel project run:
`php artisan make:model ActivityLog -m` <br>
this will create 2 files
1. ActivityLog.php in your app folder 
2. activity log migration file in your database/migration folder (something like `2020_06_21_151755_create_activity_logs_table`)<br><br>
open your **ActivityLog.php** and add the following codes inside the class {...}
`protected $fillable = [
        'device',
        'platform',
        'browser',
        'ip_address',
        'user_id',
        'user_email',
        'user_activity'
    ];`<br><br>
open your migration file in **2 above** and add the following lines inside the schema function after **$table->id();**<br>
            `$table->string('device');`<br>
            `$table->string('platform');`<br>
            `$table->string('browser');`<br>
            `$table->string('ip_address');`<br>
            `$table->string('user_id');`<br>
            `$table->string('user_email');`<br>
            `$table->string('user_activity');`<br><br>
if you don't have an authentication scaffold already in your project run: <br>
 `php artisan make:auth` for laravel 5.8 and below
for laravel 6.0 and above run:
`composer require laravel/ui`<br>
`php artisan ui vue --auth`