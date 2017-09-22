git clone https://github.com/bitshares/bitshares-2  
cd bitshares-2  
git submodule update --init --recursive  

sudo apt-get install gcc-4.9 g++-4.9 cmake make \  
                     libbz2-dev libdb++-dev libdb-dev \  
                     libssl-dev openssl libreadline-dev \  
                     autoconf libtool git  

export BOOST_ROOT=$HOME/opt/boost_1_57_0
sudo apt-get update
sudo apt-get install autotools-dev build-essential \
                     g++ libbz2-dev libicu-dev python-dev
wget -c 'http://sourceforge.net/projects/boost/files/boost/1.57.0/boost_1_57_0.tar.bz2/download'\  
     -O boost_1_57_0.tar.bz2  
sha256sum boost_1_57_0.tar.bz2  
\# "910c8c022a33ccec7f088bd65d4f14b466588dda94ba2124e78b8c57db264967"  
tar xjf boost_1_57_0.tar.bz2  
cd boost_1_57_0/  
./bootstrap.sh "--prefix=$BOOST_ROOT"  
./b2 install  

cd ../bitshares-2  
cmake -DBOOST_ROOT="$BOOST_ROOT" -DCMAKE_BUILD_TYPE=Release .  
make witness_node  

\# RPC interface  
./programs/witness_node/witness_node --rpc-endpoint="0.0.0.0:8090"  
\# "localhost:8090"  

sudo apt-get update  
sudo apt-get install supervisor  
cd /etc/supervisor/conf.d  
sudo nano sudo nano bitshares_node.conf 
 
[program:bitshares_node]  
command=/home/pma/bitshares_witness_node/bitshares-2/programs/witness_node/witness_node --rpc-endpoint="0.0.0.0:8090"  
directory=/home/pma/bitshares_witness_node/bitshares-2  
stdout_logfile=/var/log/supervisor/bitshares_node_out.log  
stderr_logfile=/var/log/supervisor/bitshares_node_err.log   
autostart=false  
autorestart=true  
numprocs=1  
user=pma  

sudo supervisorctl update   
sudo supervisorctl start bitshares_node 
sudo supervisorctl status  
sudo supervisorctl stop bitshares_node  

git fetch  
git checkout <version>  
git submodule update --init --recursive  
cmake .  
make witness_node  