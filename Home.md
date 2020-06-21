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
`composer require jenssegers/agent`<br>
Then find the config/app.php and then find **providers array** add:<br>
`Jenssegers\Agent\AgentServiceProvider::class,`<br>
In the same config/app.php file find the **aliases array** and add:<br>
`'Agent' => Jenssegers\Agent\Facades\Agent::class,`<br>
then run:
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
create a folder called "Services" in your app folder and create a file called ActivityService.php (app\services\ActivityServices.php), open your ActivityService.php file and add the following code: <br> <br>

`<?php <br>

namespace App\Services; <br>

use App\ActivityLog;
use Jenssegers\Agent\Agent;

class ActivityService
{
    protected $activityLog;
    public function __construct(
        ActivityLog $activityLog
    ) {
        $this->activityLog = $activityLog;
    }

    public function enterActivity($user_activity)
    {
        $agent = new Agent();
        $platform = $agent->platform();
        // Ubuntu, Windows, OS X, ...
        $browser = $agent->browser();
        // Chrome, IE, Safari, Firefox, ...
        $this->activityLog->create([
            'platform' => $agent->version($platform),
            'browser' => $agent->version($browser),
            'device' => $agent->device(),
            'ip_address' => \Request::ip(),
            'user_id' => \Auth::User()->id,
            'user_email' => \Auth::User()->email,
            'user_activity' => $user_activity
        ]);
    }
}
`