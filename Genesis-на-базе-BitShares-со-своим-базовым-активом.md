## Свой базовый актив и префикс публичных ключей
Свой базовый актив и префикс можно указать исключительно путем редактирования исходников форка [bitshares-core](https://github.com/bitshares/bitshares-core) с последующей сборкой необходимых модулей. Помимо этого потребуется отредактировать стандартный _genesis.json_ файл в соотвествии с выбранными префиксом и базовым активом, иначе процесс сборки не будет успешным.
## Сборка ноды и кошелька
Процесс развертки собственного genesis очень схож с разверткой ноды Bitshares, описанной в статье _Развертка witness node BitShares и CLI Wallet на linux машине из исходников_. Следуя инструкциям из данной статьи нам нужно собрать witness_node и cli_wallet используя репозиторий _utransnet-core_ (ссылка приведена в конце статьи).  
Далее для удобства собранные cli_wallet и witness_node следует скопировать в отдельную директорию и перейти в нее.
## Genesis файл
Следующий этап заключается в том, чтобы определиться со стартовым состоянием сети, который описывается в genesis файле. Можно использовать стандартный genesis файл, тогда никаких дополнительных действий не потребуется. Если же требуется кастомизировать genesis, то следует сгенерировать стандартный _genesis.json_:
```
./witness_node --create-genesis-json my-genesis.json
```
Далее нужно отредактировать _my-genesis.json_ и сохранить изменения.
## Получение blockchain id
После того, как мы определились со стартовым состоянием сети, нужно получить _blockchain id_, который явяется хешом от genesis. Все подписанные транзакции корректны только для конкретного _blockchain id_. Поэтому изменение genesis приведет к изменению _blockchain id_ и невозможности синхронизации с другими нодами, у которых предыдущее состояние genesis.  
Для получения _blockchain id_ запускаем ноду в первый раз так (если вас устраивает стандартный genesis):
```
./witness_node --data-dir dat
```
Или так (если вы задали свое состояние сети):
```
./witness_node --data-dir data --genesis-json my-genesis.json
```
Нода запустится и выведет подобное сообщение:
```
3501235ms th_a main.cpp:165 main] Started witness node on a chain with 0 blocks.
3501235ms th_a main.cpp:166 main] Chain ID is 8b7bd36a146a03d0e5d0a971e286098f41230b209d96f92465cd62bd64294824
```
Это означает, что инициализация успешно завершена и можно завершить процесс при помощи `ctrl-c`.  
На выходе мы имеем _blockchain id_, директорию `./data` и сгенерированную конфигурацию `./data/config.ini`.
## Конфигурация ноды
Для настройки ноды нужно открыть на редактирование файл `./data/config.ini` и отредактировать строчки раскомментировав их при необходимости:
```
rpc-endpoint = 127.0.0.1:11011
genesis-json = my-genesis.json
enable-stale-production = true
```
Так же следует найти строку:
```
# ID of witness controlled by this node (e.g. "1.6.5", quotes are required, may specify multiple times)
```
Ниже следует добавить следующее:
```
witness-id = "1.6.1"
witness-id = "1.6.2"
witness-id = "1.6.3"
witness-id = "1.6.4"
witness-id = "1.6.5"
witness-id = "1.6.6"
witness-id = "1.6.7"
witness-id = "1.6.8"
witness-id = "1.6.9"
witness-id = "1.6.10"
witness-id = "1.6.11"
```
Данный список содержит идентификаторы заверителей, авторизованных для подписывания блоков. Обычно на продакшене каждый заверитель расположен на своей собственной ноде, но для экспериментов вполне подойдет и такая ситуация с общей нодой для всех.  
Приватные ключи заверителей, необходимые для подписывания блоков, уже указаны в этом же конфигурационном файле:
```
# Tuple of [PublicKey, WIF private key] (may specify multiple times)
private-key = ["BTS6MRyA...T5GDW5CV","5KQwrPb...tP79zkvFD3"]
```
## Запуск генерации блоков
Начальное состояние сети задано, нода сконфигурирована, настало время запустить сеть и начать генерировать первые блоки:
```
./witness_node --data-dir data
```
Теперь можно наблюдать за генерацией блоков:
```
2322793ms th_a  main.cpp:176     main    ] Started witness node on a chain with 0 blocks.
2322794ms th_a  main.cpp:177     main    ] Chain ID is 8b7bd36a146a03d0e5d0a971e286098f41230b209d96f92465cd62bd64294824
2324613ms th_a  witness.cpp:185  block_production_loo ] Generated block #1 with timestamp 2016-01-21T22:38:40 at time 2016-01-21T22:38:40
```
Сеть запущена!  
Дальнейшие эксперименты можно делать через cli_wallet в консоли и GUI в браузере.  
Для первых шагов в cli_wallet следует изучить статью _Мануал по развертке приватного testnet_.
***
### Источники и полезные статьи
* [Мануал по развертке приватного testnet](http://docs.bitshares.org/testnet/private-testnet.html) 
* [Развертка witness node BitShares и CLI Wallet на linux машине из исходников](https://github.com/u-transnet/codebase/wiki/%D0%A0%D0%B0%D0%B7%D0%B2%D0%B5%D1%80%D1%82%D0%BA%D0%B0-witness-node-BitShares-%D0%B8-CLI-Wallet-%D0%BD%D0%B0-linux-%D0%BC%D0%B0%D1%88%D0%B8%D0%BD%D0%B5-%D0%B8%D0%B7-%D0%B8%D1%81%D1%85%D0%BE%D0%B4%D0%BD%D0%B8%D0%BA%D0%BE%D0%B2)  
* [Репозиторий utransnet-core](https://github.com/u-transnet/utransnet-core) 
* [Мануал по genesis.json для публичного testnet](http://docs.bitshares.org/testnet/2-genesis.html)  