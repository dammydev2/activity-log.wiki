### **Activity log**

This is an open source laravel project that you can use to monitor whatever post activity a user create on your project (The most reputable Laravel package provided for detecting user agent is Agent developed by Jens Segers and its the one I will use. All the information you need to know about user are accessible by using [Agent](https://github.com/jenssegers/agent)) <br>
it saves the user
* device
* platform
* browser
* IP address
* user auth id
* user auth email
* user activity

in your laravel project run:<br>
`composer require jenssegers/agent`

<br>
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
 `php artisan make:auth` for laravel 5.8 and below<br>
for laravel 6.0 and above run:
`composer require laravel/ui`<br>
`php artisan ui vue --auth`<br><br>
create a folder called "Services" in your app folder and create a file called ActivityService.php (app\services\ActivityServices.php), open your ActivityService.php file and add the following code: <br> 