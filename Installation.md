## Database
1. Create database _wpa_ with user which can access it.
2. Change settings (db, user, pass, host) in conf.php:
``` php
//DB Configuration
$cfg_db_host='127.0.0.1';
$cfg_db_user='wpa';
$cfg_db_pass='wpapass';
$cfg_db_name='wpa';

//Dicts settings
//Change to folder where we need to upload dicts
$cfg_dicts_targetFolder = "/usr/www/dicts"; //Must be hosted by server
$cfg_dicts_maxFileSize = 1e+8;

//Site
$cfg_site_url = 'http://yoursite.com/';

//Tasks
$cfg_tasks_targetFolder = "/usr/www/tasks/"; //Must be hosted by server
$cfg_tasks_maxFileSize = 1e+3;
```
3. Import to your database wpa.sql from db