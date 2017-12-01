## Процесс установки faucet "tapin"
1. Для начала подтянем исходники из репозитория на GitHub при помощи git.
    ```
    git clone --recursive https://github.com/u-tech-bitshares/faucet.git
    cd faucet
    ```
2. Далее понадобится установить все необходимые зависимости
    ```
    sudo apt-get update
    sudo apt-get install python3-pip
    pip3 install --upgrade pip
    sudo pip3 install --no-cache-dir -r requirements.txt
    sudo pip3 install --no-cache-dir uwsgi
    ```
3. Далее следует отредактировать `config.yml` файл, предоставив приватные ключи и необходимые настройки. Для начала можно скопировать `config.yml.sample`, если `config.yml` отсутствует:
    ```
    cp ./config.yml.sample ./config.yml
    ```
4. Теперь можно установить tapin
    ```
    python3 manage.py install
    ```
## Запуск faucet "tapin"
Для целей отладки запускать faucet можно так:
```
python3 manage.py runserver --host=0.0.0.0
```
Тогда API будет доступно по адресу `http://localhost:5000`.
Но для продуктового сервера лучше использовать связку uwsgi + nginx через unix socket.
Для этого нужно убедиться, что `wsgi.ini` содержит следующие строчки и они не закомментированы:
```
socket = /tmp/faucet.sock
chmod-socket = 666
vacuum = true
```
Теперь запускаем наше приложение через uwsgi:
```
uwsgi --ini wsgi.ini
```
Осталось только прописать в nginx запущенное uwsgi приложение:
```
location /api {
    include uwsgi_params;
    uwsgi_pass unix:/tmp/faucet.sock;
}
```
## Развертка через Docker
Процесс развертки faucet заметно упрощается при помощи [Docker](https://www.docker.com/): 
1. Выкачиваем репозиторий с Dockerfile:
    ```
    git checkout https://github.com/u-tech-bitshares/dockerfiles.git
    ```
2. Собираем image:
    ```
    cd dockerfiles/faucet
    docker build -t faucet:alpine .
    ```
3. Запускаем контейнер:
    ```
    docker run --name faucet -d -p 127.0.0.1:10090:9090 faucet:alpine
    ```
    Для последующих остановки и запуска контейнера используйте команды:
    ```
    docker stop faucet
    docker start faucet
    ```
4. Заворачиваем необходимые пути и порты через nginx на `127.0.0.1:10090`:
    ```
    location /api {
        include uwsgi_params;
        uwsgi_pass 127.0.0.1:10090;
    }
    ```
## Проверяем работоспособность
Faucet "tapin" принимает запрос с параметрами:
```
Path: /api/v1/accounts
Method: POST
```
Важно не забыть указать header:
```
Content-Type: application/json
```
Тело запроса должно быть таким (но с заполненными ключами):
```
{
    "account" :
    {
        "active_key" : "",
        "memo_key" : "",
        "owner_key" : "",
        "name" : "qwerty131313"
    }
}
```
Так же возможно указание дополнительных параметров `referrer` и `referrer_percent` (последний доступен в форке _Faucet RuDEX_):
```
{
    "account" :
    {
        "active_key" : "",
        "memo_key" : "",
        "owner_key" : "",
        "name" : "qwerty131313",
        "referrer" : "",
        "referrer_percent" : 50
    }
}
```
***
### Источники и полезные статьи
* [Faucet u-tech](https://github.com/u-tech-bitshares/faucet)
* [Faucet RuDEX](https://github.com/blckchnd/tapin)
* [Faucet Peerplays](https://github.com/PBSA/faucet)
* [Процесс регистрации аккаунта в BitShares изнутри](http://docs.bitshares.org/bitshares/tutorials/account-create.html)
* [Документация pybitshares, метод `create_account`](http://docs.pybitshares.com/en/latest/bitshares.html)