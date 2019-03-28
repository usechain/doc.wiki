# UseChain Mainnet 用户操作手册

### 源码安装

1）Install git

​   CentOS:

```
    $ sudo yum install git
```

​   Ubuntu：

```
    $ apt-get install git
```

​   Mac:

```
     $ brew install git
```

​   Windows: Download [git](https://git-scm.com/download) and double-click


2）Install golang
    Install latest distribution of Go if you don't have it already.
    Download [golang](https://golang.org/dl/).

    Microsoft Windows   

```
        Download version: 
                go1.12.1.windows-amd64.msi
        Set environment variables of golang：
                c:\Users\xxx> mkdir {GOPATH}
                c:\Users\xxx> set "GOPATH={GOPATH}"
                c:\Users\xxx> set "Path={GOPATH}\bin;%Path%"
```

​   Apple macOS

```
        Download version: 
                go1.12.1.darwin-amd64.tar.gz
        Decompression:
                tar -C /usr/local -xzf go1.12.1.darwin-amd64.tar.gz
        Set environment variables of golang：
                //编辑~/.bash_profile文件
                localhost:~ zxy$ vim ~/.bash_profile
                //在~/.bash_profile文件中添加以下2条命令
                export GOROOT=/usr/local/go
                export PATH=$PATH:$GOROOT/bin
                //使配置生效
                localhost:~ zxy$ sorce ~/.bash_profile
```

​   Linux

```
        Download version: 
                sudo tar -C /usr/local -xzf go1.12.1.linux-amd64.tar.gz
            Set environment variables of golang：
                //编辑~/.bashrc文件
                $ vim ~/.bashrc
                //在~/.bashrc文件中添加以下4条命令
                export GOROOT=/usr/local/go
                export GOBIN=$GOROOT/bin
                export PATH=$PATH:$GOBIN
                export GOPATH=/home/node/go
                //使配置生效
                $ sorce ~/.bashrc
```

3）Download the source from github

```
    $ git clone https://github.com/usechain/go-usechain.git
```

4）Compile the source code

```
    $ cd go-usechain
    $ make used
```

5）Run the program

```
    $ ./build/bin/used console
```

### 身份认证

请参考 [用户身份认证流程](用户身份认证流程)

### 注册矿工

需要注意注册成为矿工必须是主地址且认证审核通过

#### 1.查看主地址是否验证通过

```
> use.getCertifications(use.coinbase)
```

#### 2.矿工注册交易

矿工注册交易，必须缴纳50USE作为矿工押金

```
> use.minerRegister({from:use.accounts[0]})
```

或者

```
> use.sendTransaction({from:use.accounts[0],to:"0xfffffffffffffffffffffffffffffffff0000002",value:web3.toHui(50, "use"),data:"0x819f163a", gas:2000000, gasPrice:20000000000})
```

#### 3.查看是否注册矿工成功

```
> use.isMiner(use.accounts[0])
```

若返回值为1，则矿工注册通过；返回值为0，代表注册尚未完成或者注册失败

#### 4.矿工开启挖矿

```
> miner.start()
```

#### 5.取消成为矿工交易

```
> use.minerUnRegister({from:use.accounts[0]})
```

### 发送普通交易

```
> use.sendTransaction({from:use.accounts[0],to:"address",value:15000000000000000000})
```