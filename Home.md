# Installation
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

# API

1. Client request tasks using GET method at url `http://yoursite.com/?get_job`
2. Server sends data in json:
``` 
{
	"id": "1",
	"name": "somename",
	"type": "1", // 0 for wpa2psk, 1 for wpa2eap
        //url, hash for 0; username, challenge, response for  1
	"username": "NEVELNII",
	"challenge": "TUGYCAIUhocgvsyfiuagcilhoisgvuakfygi",
	"response": "wuut7fygwealiuvbwa",
	//dicts
        "dicts": [
		{
			"dict_id": "14",
			"dict_url": "http:\/\/inlovewith.space\/dev\/web\/dicts\/cow.txt",
			"dict_hash": "b0dec677e2b6a562790ce9cd2a77773a6995466cbba239689378317ea7f64a6d"
		},
		{
			"dict_id": "13",
			"dict_url": "http:\/\/inlovewith.space\/dev\/web\/dicts\/pass.txt",
			"dict_hash": "17bee7c3ed96c8ea20e584d9a2cf61e0fb534e775de723e6ea8febf81d3590d2"
		},
		{
			"dict_id": "11",
			"dict_url": "http:\/\/inlovewith.space\/dev\/web\/dicts\/cracked.txt.gz",
			"dict_hash": "82a330fca8b089c228225dcc7059ba43e618cba72cf10ee97ce56addaa61f6cd"
		},
		{
			"dict_id": "8",
			"dict_url": "http:\/\/inlovewith.space\/dev\/web\/dicts\/pinyin.txt.gz",
			"dict_hash": "f76e5b224d28efa778492073a8fefb553d998b7593df7984a90eafaa2d5a9cd8"
		}
	]
}
```
3. Client stats to brute and sends signal of the beginning of bruteforce in json at `http://yoursite.com/?put_job`:
```
{
    "job_status": "started",
    "task_id": id,
    "dict_id": dict_id,
    "user_key": user_key
}
```
4. Client sends result of bruteforce in json at `http://yoursite.com/?put_job`:
```
{
    'job_status': 'finished',  # Send key to server
    'task_id': id,
    'dict_id': dict_id,
    'task_status': '2', // 2 if key was found, 3 if not
    'dict_status': '1',
    'net_key': key, // empty if key was not found
    'user_key': user_key
}
```

> Client obtains `user_key` at first launch of client.py

> If `benchmark.txt` is not exist, client runs hashcat in benchmark mode and sends brute speed to server

> Every 60 seconds client sends to server at url `http://yoursite.com/?agents` json with key:
>```
>{
>    "alive": user_key
>}
>```