# LetsEncrypt NIC Wiki

## Unix

### Конфигурация

**[GENERAL]**

| Function      | Description                                                            | Default value                            |
|---------------|------------------------------------------------------------------------|------------------------------------------|
| SERVICE_ID    | Идентификатор услуги                                                   | MYSERVICE_ID                             |
| ZONE          | Список доменных зон (разделенных запятыми)                             | mydomain.ru, *.mydomain.ru, mydomain2.ru |
| ADMIN_EMAIL   | E-mail администратора certbot                                          | admin@mydomain.ru                        |
| DNS_SERVER    | Список DNS серверов для опроса                                         | ns4-cloud.nic.ru, ns8-cloud.nic.ru...    |
| TTL           | Время жизни TXT записей                                                | 10                                       |
| SLEEP         | Время ожидания пока TXT запись подхватится публичными DNS серверами    | 120                                      |
| RETRIES       | Количество попыток проверки TXT записи                                 | 3                                        |
| LE_CONFIG_DIR | Путь к директории для хранения конфигураций и сертификатов LetsEncrypt | /etc/letsencrypt                         |
| CERTBOT       | Путь к certbot                                                         | /usr/local/bin/certbot                   |
| LE_LOG        | Путь к логам certbot                                                   | /var/log/letsencrypt/letsencrypt.log     |

LE_CONFIG_DIR полезен в том случае, когда для некоторых ресурсов надо выписывать сертификаты по http challenge, а некоторые по dns challenge. В таком случае для dns challenge можно указать путь скажем /etc/letsencrypt-dns, тогда будет создана эта директория и аккаунты, конфиги, сертификаты для dns challenge будут храниться там.

**[WEBSERVER]**

| Function      | Description                                   | Default value             |
|---------------|-----------------------------------------------|---------------------------|
| ENABLED       | Флаг активации опции                          | false                     |
| TEST_CONFIG   | Команда тестирования конфигуарции веб-сервера | /usr/sbin/nginx -t        |
| RELOAD_CONFIG | Команда перезапуска веб-сервера               | /usr/sbin/nginx -s reload |

**[SMTP]**

| Function | Description                      | Default value                           |
|----------|----------------------------------|-----------------------------------------|
| ENABLED  | Флаг активации опции             | false                                   |
| SERVER   | Адрес сервера                    | 127.0.0.1                               |
| PORT     | Порт сервера                     | 25                                      |
| USERNAME | Логин                            | None                                    |
| PASSWORD | Пароль                           | None                                    |
| FROM     | Исходящий адрес почты            | robot@mydomain.ru                       |
| TO       | Реципиент (разделенные запятыми) | admin@mydomain.ru, security@mydomain.ru |

Если MTA без аутентификации, то оставьте пустыми значения USERNAME и PASSWORD.

**[SLACK]**

| Function | Description                   | Default value |
|----------|-------------------------------|---------------|
| ENABLED  | Флаг активации опции          | false         |
| WEBHOOK  | Вебхук для входящих сообшений | None          |

WEBHOOK можно найти на [странице регистрации бота](https://api.slack.com/apps) в Features -> Incoming webhooks.

**[TELEGRAM]**

| Function | Description                   | Default value |
|----------|-------------------------------|---------------|
| ENABLED  | Флаг активации опции          | false         |
| TOKEN    | Токен бота                    | None          |
| CHAT_ID  | Идентификатор чата            | None          |

Чтобы найти CHAT_ID надо отправить GET запрос на https://api.telegram.org/botXXX:YYYY/getUpdates, где XXX:YYYY это токен бота. Чтобы узнать CHAT_ID группы надо добавить бота в группу и отправить сообщение /my_id @mybotname.

**[POSTHOOK]**

| Function | Description                  | Default value |
|----------|------------------------------|---------------|
| ENABLED  | Флаг активации опции         | false         |
| SCRIPT   | Путь до исполняемого скрипта | None          |

POSTHOOK позволяет в конце запустить ваш скрипт. Может пригодится, если например захотите синхронизировать сертификаты на другие сервера.

**[LOG]**

| Function | Description                   | Default value |
|----------|-------------------------------|---------------|
| LOG_FILE | Файл журнала                  | main.log      |

Директорией расположения LOG_FILE является директория в которой расположен main. Так что надо указывать только имя файла.

## Windows

### Конфигурация

**[GENERAL]**

| Function      | Description                                                            | Default value                            |
|---------------|------------------------------------------------------------------------|------------------------------------------|
| SERVICE_ID    | Идентификатор услуги                                                   | MYSERVICE_ID                             |
| ZONE          | Список доменных зон (разделенных запятыми)                             | mydomain.ru, *.mydomain.ru, mydomain2.ru |
| ADMIN_EMAIL   | E-mail администратора certbot                                          | admin@mydomain.ru                        |
| DNS_SERVER    | Список DNS серверов для опроса                                         | ns4-cloud.nic.ru, ns8-cloud.nic.ru...    |
| TTL           | Время жизни TXT записей                                                | 10                                       |
| SLEEP         | Время ожидания пока TXT запись подхватится публичными DNS серверами    | 120                                      |
| RETRIES       | Количество попыток проверки TXT записи                                 | 3                                        |
| LE_CONFIG_DIR | Путь к директории для хранения конфигураций и сертификатов LetsEncrypt | c:\\\\letsencrypt                        |
| CERTBOT       | Путь к certbot                                                         | c:\\\\certbot\\\\bin\\\\certbot.exe      |
| LE_LOG        | Путь к логам certbot                                                   | c:\\\\certbot\\\\log\\\\letsencrypt.log  |

**[WEBSERVER]**

| Function      | Description                                   | Default value                          |
|---------------|-----------------------------------------------|----------------------------------------|
| ENABLED       | Флаг активации опции                          | false                                  |
| TEST_CONFIG   | Команда тестирования конфигуарции веб-сервера | c:\\\\nginx\\\\sbin\\\\nginx -t        |
| RELOAD_CONFIG | Команда перезапуска веб-сервера               | c:\\\\nginx\\\\sbin\\\\nginx -s reload |

## Параметры запуска

| Key | Description                                  |
|-----|----------------------------------------------|
| -h  | Справочник                                   |
| -v  | Показывать информационные сообщения          |
| -t  | Тестовый запуск (сертификат не выписывается) |
| -n  | Выписать новый сертификат                    |
| -a  | Добавить/заменить данные аутентификации      |

По-умолчанию приложение обновляет сертификаты. Так что первый запуск следует производить с ключом -n.