##  Сборка кошелька
1. Для начала нам понадобится Node.js версии 6 и выше. Самый простой способ установить Node.js - это воспользоваться [NVM](https://github.com/creationix/nvm). Установить NVM и Node.js 6+ можно следующими командами:
    ```
    curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.30.2/install.sh | bash
    nvm install v6
    nvm use v6
    ```
2. Node.js нужной версии установлен, настало время скачать исходники кошелька и при необходимости сделать сборку. Исходники можно взять из оригинального репозитория BitShares или же можно воспользоваться необходимым форком (ссылки на наш и на оригинальный репозиторий есть в конце статьи).  
Сделать это можно при помощи git:
    ```
    git clone https://github.com/bitshares/bitshares-ui.git
    cd bitshares-ui
    ```
3. Последний подготовительный этап к сборке и запуску кошелька - это установка необходимых зависимостей:
    ```
    npm install
    ```
    Выполнять команду следует из директории склонированного репозитория.
4. Для размещения кошелька на продакшене нам понадобится сделать сборку
и разместить её при помощи NGINX или Apache. Сборка делается это следующим образом:
    ```
    npm run build
    ```
    Сборка появится в директории `./build/dist/`. Возможно, понадобится предварительная установка [NPM](https://www.npmjs.com/). Сделать это можно через apt-get:
    ```
    sudo apt-get update
    sudo apt-get install npm
    ```
##  Запуск кошелька
### Запуск для отладки (dev server)
Для отладки dev версии кошелька его можно запускать прямо через NPM:
```
npm start
```
Выполнять команду следует из директории склонированного репозитория.  
После успешной сборки GUI будет доступен на порту 8080.
### Запуск на продакшене через ngnix (production server)
Для запуска GUI на продуктовом сервере обязателен шаг 4 процесса сборки кошелька.  
Для запуска достаточно указать директорию со сборкой в конфигурации nginx. Пример рабочей конфигурации приведен в конце статьи в разделе с ссылками.  
Рекомендуется использовать директорию `/etc/nginx/sites-available` и symlink в директории `/etc/nginx/sites-enabled` за место сваливания всего в конфиг nginx.
## Развертка через Docker
Процесс развертки референтного кошелька заметно упрощается при помощи [Docker](https://www.docker.com/): 
1. Выкачиваем репозиторий с Dockerfile:
    ```
    git checkout https://github.com/u-tech-bitshares/dockerfiles.git
    ```
2. Собираем image:
    ```
    cd dockerfiles/bitshares-ui
    docker build -t bitshares-ui:alpine .
    ```
3. Запускаем контейнер:
    ```
    docker run --name bts-ui -d -p 127.0.0.1:10080:80 bitshares-ui:alpine
    ```
    Для последующих остановки и запуска контейнера используйте команды:
    ```
    docker stop bts-ui
    docker start bts-ui
    ```
4. Заворачиваем необходимые пути и порты через nginx на `127.0.0.1:10080`
***
### Источники и полезные статьи
* [Репозиторий GUI BitShares](https://github.com/u-transnet/utransnet-ui)  
* [Репозиторий GUI u-transnet](https://github.com/bitshares/bitshares-ui)  
* [Оригинальный мануал](https://github.com/bitshares/bitshares-ui/blob/staging/README.md)  
* [Пример конфигурации nginx](https://github.com/bitshares/bitshares-ui/blob/staging/nginx.local.conf)  
* [Документация Docker](https://docs.docker.com/)  
