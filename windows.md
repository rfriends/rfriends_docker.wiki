## dockerで「rfriendsでラジオ録音」   
   
　rfriendsがどんなものか試してみたい方のためにdocker環境用に作成しました。 
  
　dockerに関しては初心者ですので、突っ込みどころ満載だと思います。  
  
## １．docker環境  
  
### 1.1 docker engine  
  
　docker環境に関しては構築済みを前提に話を進めます。  
sudoなしで実行できるよう設定してください。  

UbuntuにDockerをインストールする簡単な方法です。  
```
sudo apt update && sudo apt install curl -y  
curl https://get.docker.com | sudo sh  
sudo chmod 666 /var/run/docker.sock  
```
### 1.2 docker desktop (windows)  
  
・Windows に Docker Desktop をインストール  
https://docs.docker.jp/docker-for-windows/install.html  
に従って、docker desktopをインストールしてください。 
  
・次に、Git Bashをインストールしてください。  
https://gitforwindows.org/  
     
## ２．実行  
  
　Dockerイメージの作成から実行まで。  
  
１）Dockerfile  
  
rfriends_docker.gitをクローンする。これはubuntu 24.04にrfriends3をインストールして実行します。  
rfriends_docker.git内にDockerfile他必要なファイルがそろっています。  
terminalを開いて、(docker desktp windowsの場合は、Git Bash)

```
cd ~/  
sudo apt-get -y install git  
rm -rf rfriends_docker
git clone https://github.com/rfriends/rfriends_docker.git  
```  

２）Dockerイメージの作成  
  
ホストでidを実行する。 
```
id  
```
uid=1000(user) gid=1000(user)
  
Dockerfileのuid,gidを設定してください。  
ENV uid=1000  
ENV gid=1000  
  
コンテナのビルドをおこないます。  
実行には時間がかかります。  
  
```
cd rfriends_docker  
docker build ./ -t rfriends3  
```  
Successfully built xxxxxxxxxxxx   
Successfully tagged rfriends3:latest  
  
と表示されたら成功です。  
  
> [!TIP]
> "permission denied"のエラーが出る場合は以下を試してみてください。   
> sudo chmod 666 /var/run/docker.sock  
  
３）Dockerイメージ一覧を確認  
```
docker images  
```
REPOSITORY TAG IMAGE ID CREATED SIZE   
rfriends3  
  
４）Dockerコンテナの起動  
  
ホスト側で以下を実行してください。  
  
```
sh rfriends_docker.sh
  
docker desktop windowsの場合は
sh rfriends_docker_win.sh
```

５）rfriendsの実行  
  
コンテナのIPアドレスを172.17.0.2とすると、
   
docker desktop windowsの場合は  
ipconfigでホスト（windowspc）のIPアドレスを確認して、  
  
ホスト側のブラウザで、
```
http://IPアドレス:8000
```
と入力するとrfriends3が表示されます。
 
> [!TIP]  
> ホストのIPアドレス:8000を入力すると、  
> 同一LAN内の他のPCからアクセスできます。  
  
使用法については、チュートリアルを参考にしてください。  
[チュートリアル](https://github.com/rfriends/rfriends3/wiki/%EF%BC%90%EF%BC%90%EF%BC%8E%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB) 
  
６）終了  
```
ctl-cでコンテナを終了させてください。
```
  
## ３．データ保存・復元  
  
$HOME/share/smbdir/usr2  
$HOME/share/rfriends3/config  
  
コンテナを終了させても、上記の場所に録音データ、パラメータ設定が保存されています。 
しかし、予約データ、定期実行処理設定は消えてしまいます。  
以下の修正により、コンテナの再起動時に（ほぼ）戻すことが可能になります。  
   
> [!CAUTION]
> 以下の修正はよく理解してから行ってください。  
> 修正を誤ると正常に動作しなくなります。 
> 　　
   
### 3.1 現在の定期処理の設定を保存  
  
**定期処理を行わない場合は、この処理は不要です。**  
  
・コンテナが動作中に現在の定期処理（crontab）の設定を保存する。  
rfriends3で、設定-定期実行-登録で  
「crontab登録」を **2回** 実行する。  
これにより、$HOME/share/rfriends3/config/crontab.bak  
が作成されます。  
  
### 3.2 ctrl-cでコンテナを終了する。  
  
### 3.3 定期処理の復元設定  
  
**定期処理を行わない場合は、この処理は不要です。**  
  
crontab.confを確認・編集する  
  
```  
cd $HOME/share/rfriends3/config  
cp crontab.bak crontab.conf  
vi crontab.conf   
```  
  
> [!CAUTION]
> この処理を行うと、以降rfriends3で定期処理を編集しても
> コンテナを再起動すると$HOME/share/rfriends3/config/crontab.confの設定に戻ります。  
>   
   
### 3.4 予約処理の復元設定  
 
**全てのデイリー処理を実行する場合は、この修正は不要です。**   
  
docker_start.sh のデイリー処理のoptの個所を修正する。
  
実行したい処理のみ 1 にする。   
  
### 3.5 コンテナを再作成後、スタートする。  
```
cd rfriends_docker  
docker build ./ -t rfriends3  
sh rfriends_docker.sh  
```  
### 3.6 確認 
  
以下を確認してください。  
定期実行処理の設定がされていること。  
予約処理等デイリー処理が実行されていること。  
  
以上  

## Docker Engine   
   
　ubuntuにDocker Engineをインストールして実行する。
  
## １．Docker Engineのインストール  
  
```
sudo apt update && sudo apt install curl -y  
curl https://get.docker.com | sudo sh  
sudo chmod 666 /var/run/docker.sock  
```
     
## ２．実行  
  
　Dockerイメージの作成から実行まではTerminal上で以下の操作を行ってください。  
　
### 2.1 rfriends_docker.gitをクローンする。  
  
```
cd ~/
rm -rf rfriends_docker
git clone https://github.com/rfriends/rfriends_docker.git   
```
 
### 2.2 rfriends3のイメージを作成し実行する。

１）ホストでidを実行する。 
```
id  
```
uid=1000(user) gid=1000(user)
  
２）Dockerファイルを修正する。  
  
```
cd rfriends_docker  
Dockerファイルの修正  
```
   
Dockerfileのuid,gidを設定してください。  
ENV uid=1000  
ENV gid=1000    
  
３）イメージの作成および実行を行う。  
  
```
sh rfriends_docker.sh  
```
Successfully built xxxxxxxxxxxx   
Successfully tagged rfriends3:latest  
  
と表示されたら成功です。  
  
> [!TIP]
> "permission denied"のエラーが出る場合は以下を試してみてください。   
> sudo chmod 666 /var/run/docker.sock  
  
４）rfriends3にアクセスする  
  
ホスト側で以下を実行してください。  
  
コンテナのIPアドレスを172.17.0.2の場合、
```
http://172.17.0.2:8000
```
と入力するとrfriends3が表示されます。
 
> [!TIP]  
> ホストのIPアドレス:8000を入力すると、  
> 同一LAN内の他のPCからアクセスできます。  
    
５）終了  
```
Terminalでctl-cを入力してコンテナを終了させてください。
```
  
以上  
  
  
  

  
  
  
