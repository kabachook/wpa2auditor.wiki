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
## Получение задания
Обратившись к get_job.php, страница вернет json в формате {name:"название таска", url:"путь до hccap файла на сервере для скачивания", [массив url'ов для скачивания словарей]}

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
