## Red privada

"An Ethereum network is a private network if the nodes are not connected to the main network nodes. In this context private only means reserved or isolated, rather than protected or secure."

#### Carpeta dedicada

```
mkdir FolderName
```

#### Creacion de archivo genesis.json (utilizando SimpleGenesis).

```
wget https://raw.githubusercontent.com/yoLUkAsss/DEscrutinio/master/docs/SimpleGenesis/genesis.json
```

#### Inicialización de la configuración BlockChain

```
geth --datadir FolderName --networkid 12345 init genesis.json
```

Hay que tener en cuenta el parametro networkid, dicho parametro es un identificador de la red para los diferentes nodos participantes. Es indispensable utilizar un valor diferente de 1 (identificador de la red principal).

#### Inicialización de la red como nodo participante

```
geth --rpc --rpcport "8545" --rpcaddr "127.0.0.1" --rpccorsdomain "*" --datadir FolderName --networkid 12345 --port "30303" --rpcapi "personal,db,eth,net,web3" --mine
```

Los parametros rpc pertenecientes a la configuración del rpc-server. Utilizamos "--mine" para comenzar a minar la red.



###### Para mas información:

Ver [001] y [009].
En [009] existe un apartado sobre Private Networks.


