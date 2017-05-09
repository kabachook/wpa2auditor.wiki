# Installation
## Database
1. Create database wpa with user which can acces it.
2. Change settings (db, user, pass, host) in conf.php 
3. Import to your database wpa.sql from db/

## Upload files
### Change in conf.php 
1. targetFolder to location dicts folder on your server
2. maxFileSize to max size for uploads file (! it must be less than max_post_size and upload_max_filesize)
3. Change site_url to dicts on your site

# API
## Клиент - Сервер
Клиент = К, Сервер = С
1. К запрашивает у С данные о задании через get_job.php. С отдает json формата {id:"ид_таска", name:"имя таска", url:"путь для скачивания таска", {"номер словаря" : "путь для скачивания словаря"}}
2. Клиент скачивает таск и **i** словарь. 
3. Запускается брут и клиент передает в формате JSON данные в put_job.php формата {status_job:"статус", task_id: "task_id", dict_id:"dict_id"}. Где статус = "start
. Тем самым сообщая серверу какое задание и какой словарь сейчас выполняется.
4. По окончанию выполнения одного словаря, клиент передает серверу в put_job.php JSON формата {job_status:"статус", task_id: "task_id", dict_id:"dict_id", task_status="task_status", dict_status="dict_status", net_key;"net_key"}, но статус = "finish". task_status - статус выполнения таска, завершен успешно (передается пароль в net_key), завершен безуспешно (т.е. словарь прогнал, но пароль не нашел (net_key пустой)). dict_status - статус словаря, должен быть равен 1.
После того как один словарь прогнали клиент возвращается к шагу 2, тем самым скачивая второй, третий и т.д. словарь.

## Получение задания (get_job.php)
Сервер возвращает на запрос к get_job.php JSON формата {id:"ид_таска", name:"имя таска", url:"путь для скачивания таска", {"номер словаря" : "путь для скачивания словаря"}}

## Загрузка таска (put_job.php)
На сервер в файл put_job.php в JSON формата {job_status:"статус", task_id: "task_id", dict_id:"dict_id", task_status="task_status", dict_status="dict_status", net_key;"net_key"} отправляют данные.

# Установка
## База данных
1. Создать базу wpa с пользователем, имеющим доступ к ней
2. В файле настроек conf.php изменить параметры (db, user, pass, host) на те, с которым вы подключаетесь к базе
3. Импортировать wpa.sql из папки db в вашу базу

## Загрузка файлов
### В файле conf.php
1. Изменить targetFolder на путь к папке dicts на вашем **сервере** (пример, /var/www/html/web/dicts)
2. Изменить maxFileSize на максимальный размер загружаемых словарей (Внимание! Размер файла указывается в байтах, но с учетом того, что 1 байт = 1000 килобайт, и размер загружаемого словаря не может быть больше чем ограничение установленное в php.ini max_post_size и upload_max_filesize)
3. Изменить site_url на полный путь (c http) до папки web на вашем сайте (пример, http://example.com/web/)
4. cfg_tasks_targetFolder - путь к папке где лежат таски
5. cfg_tasks_maxFileSize - максимальный размер таска
