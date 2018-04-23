## Instalando GETH

### Herramientas a instalar/usar:

* curl, go, git, gcc, go-lang, go-ethereum

#### curl:
```
sudo apt install curl
```

#### go(desde tar.gz):
```
curl -O https://storage.googleapis.com/golang/go1.7.3.linux-amd64.tar.gz
```
* descomprimirlo en /usr/local
```
sudo tar -C /usr/local -xzf go1.7.3.linux-amd64.tar.gz
```
* set gopath y path
```
mkdir -p ~/go; echo "export GOPATH=$HOME/go" >> ~/.bashrc
echo "export PATH=$PATH:$HOME/go/bin:/usr/local/go/bin" >> ~/.bashrc
source ~/.bashrc
```

#### git:
```
sudo apt-get install git-core
```

#### compilador C:
```
sudo apt-get install build-essential
```

#### go-lang:
```
sudo apt-get install golang
```

#### go-ethereum o Geth:
```
git clone https://github.com/ethereum/go-ethereum
cd go-ethereum
git checkout tags/v1.7.3
make geth
sudo cp build/bin/geth /usr/local/bin
```