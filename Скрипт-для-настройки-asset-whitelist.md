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
   Если в вашей OS уже установлена версия Boost 1.57.0 и выше, то этот шаг можно пропустить.
3. После установки всех зависимостей и загрузки исходников BitShares мы можем собрать cli_wallet. Для этого нужно 
   запустить cmake для конфигурации, а затем произвести сборку из исходников при помощи make.
   ```
   cmake -DBOOST_ROOT="$BOOST_ROOT" . 
   make
   ```
   В процессе сборки возможны ошибки:
   ```
   error: ‘HASH’ was not declared in this scope #define FC_GIT_REVISION_UNIX_TIMESTAMP HEAD-HASH-NOTFOUND
   ```
   Для ее исправления закомментируйте секцию if else 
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

***
### Примечания
На момент 03.10.2017 существует [баг](https://github.com/bitshares/bitshares-core/issues/314) с ssl в cli_wallet в macOS Sierra и Windows - не получается подключиться к public testnet.

***
### Источники и полезные статьи
1. [Оригинальный туториал](http://docs.bitshares.org/testnet/public-testnet-howto.html)