##  Через cli_wallet в public tesnet
1. Клонируем исходники public bitshares testnet и все необходимые подмодули:
   ```
   git clone https://github.com/cryptonomex/graphene --recursive
   ```
2. Тянем необходимые зависимости для чистой Ubuntu 14.04 LTS:
   ```
   sudo apt-get install gcc-4.9 g++-4.9 cmake make \ libbz2-dev libdb++-dev libdb-dev \ libssl-dev openssl 
   libreadline-dev \ autoconf libtool git
   ```
3. Если в вашей OS уже установлена версия Boost 1.57.0 и выше, то этот шаг можно пропустить.
   Библиотека Boost поставляемая с Ubuntu 15.04 устарела, необходимо скачать и установить Boost 1.60.0.
   ```
   export BOOST_ROOT=$HOME/opt/boost_1_60_0 
   sudo apt-get update 
   sudo apt-get install autotools-dev build-essential \ g++ libbz2-dev libicu-dev python-dev 
   wget -c 'http://sourceforge.net/projects/boost/files/boost/1.60.0/boost_1_60_0.tar.bz2/download'\ -O 
   boost_1_60_0.tar.bz2 
   sha256sum boost_1_60_0.tar.bz2 # "686affff989ac2488f79a97b9479efb9f2abae035b5ed4d8226de6857933fd3b" 
   tar xjf boost_1_60_0.tar.bz2 cd boost_1_60_0/ ./bootstrap.sh "--prefix=$BOOST_ROOT" 
   ./b2 install
   ```
   Команда `sha256sum boost_1_60_0.tar.bz2` служит для проверки валидности скачанного архива, ее вывод должен 
   совпадать с содержимым следующей закомментированной строки. 
4. Для корректного последующего импорта private_key в cli_wallet необходимо в файле:
   ```
   ./libraries/chain/include/graphene/chain/config.hpp
   ```
   изменить значения констант на
   ```
   #define GRAPHENE_SYMBOL "TEST"
   #define GRAPHENE_ADDRESS_PREFIX "TEST"
   ```
5. После установки всех зависимостей и загрузки исходников BitShares мы можем собрать cli_wallet. Для этого нужно 
   запустить cmake для конфигурации, а затем произвести сборку из исходников при помощи make.
   ```
   cmake -DBOOST_ROOT="$BOOST_ROOT" . 
   make
   ```
   В процессе сборки возможны ошибки:
   ```
   error: ‘HASH’ was not declared in this scope #define FC_GIT_REVISION_UNIX_TIMESTAMP HEAD-HASH-NOTFOUND
   ```
   Для их исправления закомментируйте секцию if else 
   ```
   if(NOT hash)
     set(${_var} "HEAD-HASH-NOTFOUND" PARENT_SCOPE)
     return()
   endif() 
   ```
   в файле
   ```
   ./graphene/libraries/fc/GitVersionGen/GetGitRevisionDescription.cmake
   ```
   Выполните снова make и процесс сборки начнется с места ошибки. Если возникают ошибки в файлах: 
   ```
   git_revision.cpp
   ```
   перейтите в этот файл и поменяйте значения констант на:
   ```
   #define FC_GIT_REVISION_SHA "cb627980a5ff5f65fe129414dd96d3c2bd51b095"
   #define FC_GIT_REVISION_UNIX_TIMESTAMP 1496617993
   ```
   Выполните снова make и процесс сборки начнется с места ошибки.
6. Запустите cli_wallet указав адрес ноды и chain_id для public_testnet в параметрах:
   ```
   ./programs/cli_wallet/cli_wallet -s wss://node.testnet.bitshares.eu --chain-id 
   39f5e2ede1f8bc1a3a54a7914414e3779e33193f1f5693510e73cb7a87617447
   ```
   Введите пароль для сессии (произвольно) и разблокируйте кошелек:
   ```
   new >>> set_password qwerty12345
   locked >>> unlock qwerty12345
   ```
7. Необходимо импортировать в cli_wallet private_key от аккаутна (в конкретном случае testdev2) выпустившего 
   asset:
   ```
   unlocked >>> import_key testdev2 5KaGGE48B1Cdc6cr1LYPaDfPmo9Mhu2pT9NwtdXEdzhYrhfEhXA
   ```
8. Выполните настройку white_list и black_list для вашего asset выполнив скрипт с вашими значениями для 
   whitelist_authorities, blacklist_authorities, whitelist_markets, blacklist_markets. При этом очень важно 
   передавать структуру assert_options целиком скопированную из ответа метода get_asset.
   Пример скрипта:
   ```
   update_asset TESTDEV null {"max_supply": 100000000,"market_fee_percent": 0,"max_market_fee": 
   2,"issuer_permissions": 79,"flags": 2,"core_exchange_rate": {"base": {"amount": 100000,"asset_id": 
   "1.3.0"},"quote": {"amount": 100000,"asset_id": "1.3.362"}},"whitelist_authorities":
   ["1.2.3973"],"blacklist_authorities": ["1.2.3977"],"whitelist_markets": [],"blacklist_markets": 
   [],"description": "{\"main\":\"\",\"market\":\"\"}","extensions": []} true
   ```
9. Важно не забывать, что после п.п. 8 будет лишь определен перечень учеток, которым разрешено **раздавать права** на указанный актив. Допустим, в этот перечень включен Боб. Чтобы операции с активом, защищенным whitelisting'ом стали возможны для Алисы, необходимо ее добавление  одним из перечисленных в п.п.8 аккаунтов (Бобом) в свой белый список учетных записей (это отдельная сущность, относящаяся уже к самому авторизующему операции с активом аккаунту, а не к самому активу. Естественно, ни у кого из п.п.8 Алиса не должна фигурировать в черном списке, иначе разрешение будет аннулировано.
В исходниках Graphene описание есть [тут](https://github.com/cryptonomex/graphene/blob/d7de6f63e8e29de42af8d06e0029d89fcfddf4fa/libraries/chain/include/graphene/chain/protocol/account.hpp#L163).

## Примечания
На момент 03.10.2017 существует [баг](https://github.com/bitshares/bitshares-core/issues/314) с ssl в cli_wallet в macOS Sierra и Windows - не получается подключиться к public testnet. В Linux такой проблемы нет.
***
## Источники и полезные статьи
1. Оригинальный [туториал](http://docs.bitshares.org/testnet/public-testnet-howto.html) public testnet.
2. [Хак](https://bitsharestalk.org/index.php/topic,21079.15.html) с обходом ошибки импорта private_key в cli_wallet.
3. Оригинальный [туториал](http://docs.bitshares.org/integration/asset-whitelist.html) для настройки while/black list для asset.