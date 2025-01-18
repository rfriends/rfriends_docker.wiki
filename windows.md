## Docker Desktop for windows   
   
　windowsにDocker Desktopをインストールして実行する。
  
## １．Docker Desktopのインストール  
  
```
https://docs.docker.jp/docker-for-windows/install.html  
に従って、Docker Desktopをインストールしてください。 
  
・次に、Git Bashをインストールしてください。  
https://gitforwindows.org/  
```
     
## ２．実行  
  
  まず、Git Bashを実行します。  
　Dockerイメージの作成から実行まではGit Bashで以下の操作を行ってください。  
　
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
  
ipconfigでホスト（windowspc）のIPアドレスを確認して、  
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
  
  
  

  
  
  
