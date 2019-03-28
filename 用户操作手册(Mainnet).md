# UseChain Mainnet 用户操作手册

### 源码安装
！需要注意，go-usechain 源码下载完成后，需放到GOPATH/src/github.com/usechain下面。可以直接在该目录下执行git clone。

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

### 如何挖矿

请参考 [如何挖矿](Miner)
需要注意注册成为矿工必须是主地址且认证审核通过。

### 发送普通交易

```
> use.sendTransaction({from:use.accounts[0],to:"address",value:15000000000000000000})
```