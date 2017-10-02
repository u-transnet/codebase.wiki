##  Через cli_wallet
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
   cmake -DBOOST_ROOT="$BOOST_ROOT" -DCMAKE_BUILD_TYPE=Release . 
   make
   ```

***
### Источники и полезные статьи
1. [Оригинальный туториал](http://docs.bitshares.org/testnet/public-testnet-howto.html)