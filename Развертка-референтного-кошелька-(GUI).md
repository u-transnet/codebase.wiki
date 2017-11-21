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
    Сборка появится в директории `./build/dist/`.
##  Запуск кошелька
### Запуск для отладки (dev server)
### Запуск на продакшене через ngnix (production server)
***
### Источники и полезные статьи
* [Репозиторий GUI BitShares](https://github.com/u-transnet/utransnet-ui)  
* [Репозиторий GUI u-transnet](https://github.com/bitshares/bitshares-ui)  
* [Оригинальный мануал](https://github.com/bitshares/bitshares-ui/blob/staging/README.md)  
* [Пример конфигурации nginx](https://github.com/bitshares/bitshares-ui/blob/staging/nginx.local.conf)  
