config.ini это файл по умолчанию где хранятся настройки galvarda-public, он находится в корне проекта. Глобальной переменной в коде **MainConfigFile** устанавливается полный путь до файла конфигурации.

## mysql
host - Адрес MySQL сервера

port - Порт MySQL сервера

db_name - Имя базы данных

login - Имя пользователя который использует сайт

password - Пароль пользователя

## WorkMode (режим работы)
externalStorage - True/не True, если True использует внешнее хранилище, см externalStorageURLs

externalStorageURLs - Адреса внешних хранилищ, ожидает что по адресу example.com/b/[BookID]/fb2 будет переадресация на статик файла книги. Адреса пишутся через пробел

internalStorage - Абсолютный или относительный путь до архивов с книгами, если externalStorage не True