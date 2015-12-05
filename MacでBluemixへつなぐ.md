# Dockerの導入
http://docs.docker.com/engine/installation/
ここからリンクをたどるとたどると、Docker-toolboxを入れろと言われる。
https://www.docker.com/docker-toolbox
DockerとVirtualboxなどがセットになっている模様。

注)Bliemixにつなぐだけなら、↓以下のDockerクライアントだけでいいらしい。
  - OS X 64 ビット: https://get.docker.com/builds/Darwin/x86_64/docker-1.8.1
  - OS X 32 ビット: https://get.docker.com/builds/Darwin/i386/docker-1.8.1

スクリーンショットは[こちら](MacへDocker Toolboxを入れる)

ちなみに、途中で「QuickStart」の選択で"Docker Quickstart Terminal"を選択したら、ターミナルが動いた。
```
(default) Starting VM...
Waiting for machine to be running, this may take a few minutes...
Machine is running, waiting for SSH to be available...
Detecting operating system of created instance...
Detecting the provisioner...
Provisioning with boot2docker...
Copying certs to the local machine directory...
Copying certs to the remote machine...
Setting Docker configuration on the remote daemon...
Checking connection to Docker...
Docker is up and running!
To see how to connect Docker to this machine, run: /usr/local/bin/docker-machine env default
Setting environment variables for machine default...



                        ##         .
                  ## ## ##        ==
               ## ## ## ## ##    ===
           /"""""""""""""""""\___/ ===
      ~~~ {~~ ~~~~ ~~~ ~~~~ ~~~ ~ /  ===- ~~~
           \______ o           __/
             \    \         __/
              \____\_______/


docker is configured to use the default machine with IP 192.168.99.100
For help getting started, check out the docs at https://docs.docker.com

$
```
最終的には、Docker 1.8ではなくて1.9が入った。
```
$ docker -v
Docker version 1.9.1, build a34a1d5
```

# Cloud Foundry CLIのインストール
GitHub リポジトリーから Cloud Foundry CLI バージョン 6.11.3 以降をインストール。
https://github.com/cloudfoundry/cli/releases


cf install-plugin https://static-ice.ng.bluemix.net/ibm-containers-mac

# IBM Containers Cloud Foundry プラグインのインストール

# 参考URL
https://www.ng.bluemix.net/docs/containers/container_cli_cfic.html
「IBM Containers プラグイン」
