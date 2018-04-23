------------------
### Para ver los logs generados por el nodo
#### En una consola secundaria, mostrar los logs de la red
```
touch eth.log
tail -f eth.log
```
------------------
### Para crear la red privada

#### Configurar archivo genesis.json
```
wget https://github.com/yoLUkAsss/EscrutinioP2P/raw/master/docs/SimpleGenesis/genesis.json
```
#### crear carpeta en la que se guardara la informacion de la red privada, "folder"(se utilizara en los siguientes comandos)
```
mkdir folder
```
#### inicializar la red por primera vez
```
geth --datadir folder --networkid 1907 init genesis.json
```
#### Inicializar la consola (si creaste el archivo de logeo al comienzo, agregando 2> eth.log imprime los logs de la red)
```
geth --rpc --rpcport "8545" --rpcaddr "127.0.0.1" --rpccorsdomain "*" --datadir folder --networkid 1907 --port "30303" --rpcapi "personal,db,eth,net,web3" console 2> eth.log
```

----------------------
### Dentro de la consola geth

#### Crear una Cuenta, desbloquearla y comenzar a minar
```
personal.newAccount()
personal.unlockAccount(eth.accounts[0]) //por 5 minutos
personal.unlockAccount(eth.accounts[0], password, 0) //para siempre, este caso "jstrike1234"
eth.mining
miner.start()
eth.mining
```
---------------------
### Conexion entre nodos

* Es necesario que los nodos que se conectaran se hayan creado con la misma configuracion(genesis.json)

##### Buscar enode(y la ip de la pc) y enviarselo al nodo a conectar
```
admin.nodeInfo
```
##### Para agregar el nodo
```
admin.addPeer(enode-info)
```
##### Por ejemplo:
```
admin.addPeer("enode://cf18bd6e22bc0dc9cf1c4ec74a264b712f457043e012b6a9584e33288d89b49e4077330620215d8ddf3937e93d828d9095b5274f1ad9d17860e2be7d9000e22f@192.168.0.250:30303")
```
---------------------
#### Ejemplos de envio de ether
```
eth.sendTransaction({from: '0x036a03fc47084741f83938296a1c8ef67f6e34fa', to: '0xa8ade7feab1ece71446bed25fa0cf6745c19c3d5', value: web3.toWei(1, "ether")})
eth.sendTransaction({from: eth.accounts[0], to: '0xa8ade7feab1ece71446bed25fa0cf6745c19c3d5', value: web3.toWei(1, "ether")})
eth.sendTransaction({from: eth.accounts[0], to: eth.accounts[1], value: web3.toWei(1, "ether")})
```
---------------------
#### ISSUES

* Si la cuenta creada dentro de la red no esta consiguiendo ether, una vez comenzado a minar, quizas no esta seteado esa cuenta como el principal(aka nodo a conseguir el ether), setearlo con el siguiente comando
```
miner.setEtherbase(eth.accounts[0])
```
* Tener cuidado al ejecutar miner.start(), por default si no le pasas parametros, el nodo comienza a minar usando todos los procesadores. Se le puede la cantidad que va a utilizar, ej: miner.start(1).