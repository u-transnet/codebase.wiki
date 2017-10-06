## Faucets
## Процесс развертки faucet "tapin"
```
cd tapin
sudo apt-get update
sudo apt-get install python3-pip
pip3 install --upgrade pip
sudo pip3 install --no-cache-dir -r requirements.txt
sudo pip3 install --no-cache-dir uwsgi
python3 manage.py install
python3 manage.py runserver --host=0.0.0.0
```
```
[program:faucet]
user=pma
directory=/home/pma/faucet/tapin                      
command=python3 /home/pma/faucet/tapin/manage.py runserver --host=0.0.0.0
stdout_logfile=/var/log/supervisor/faucet_out.log
stderr_logfile=/var/log/supervisor/faucet_err.log
autostart=false
autorestart=true
numprocs=1
```
url: `http://188.166.90.74:5000/api/v1/accounts`  
Method: `POST`  
`Content-Type: application/json`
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
```
{
    "account" :
    {
        "active_key" : "",
        "memo_key" : "",
        "owner_key" : "",
        "name" : "qwerty131313",
        "registrar" : "",
        "referrer" : "",
        "referrer_percent" : 50
    }
}
```
***
### Полезные ссылки
* [Faucet "tapin"](https://github.com/denis4net/tapin)
* [Faucet RuDEX](https://github.com/blckchnd/tapin)
* [Faucet Peerplays](https://github.com/PBSA/faucet)
* [Процесс регистрации аккаунта в BitShares изнутри](http://docs.bitshares.org/bitshares/tutorials/account-create.html)
* [Документация pybitshares, метод `create_account`](http://docs.pybitshares.com/en/latest/bitshares.html)
***
### Draft
и в nginx - останется только прописать что то вроде
```
location /api
  {
          if ($request_method = 'OPTIONS') {
            add_header 'Access-Control-Allow-Origin' '*';
            add_header 'Access-Control-Allow-Methods' 'GET, POST, OPTIONS';
            add_header 'Access-Control-Allow-Headers' 'DNT,X-CustomHeader,Keep-Alive,User-Agent,X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Content-Range,Range';
            add_header 'Access-Control-Max-Age' 1728000;
            add_header 'Content-Type' 'text/plain charset=UTF-8';
            add_header 'Content-Length' 0;
            return 204;
         }

    proxy_http_version 1.1;
          proxy_set_header Upgrade $http_upgrade;
          proxy_set_header Connection 'upgrade';
          proxy_set_header Host $host;
          proxy_set_header X-Real-IP $remote_addr;
          proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
          proxy_set_header X-Forwarded-Proto $scheme;
          proxy_cache_bypass $http_upgrade;
          proxy_pass http://127.0.0.1:9090/api;
        }
```