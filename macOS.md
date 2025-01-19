
## Docker Desktop for macOS   
   
　macにDocker Desktopをインストールして実行する。
  
![スクリーンショット 2025-01-19 6 09 59](https://github.com/user-attachments/assets/8f44b07a-9fca-435e-a9b2-1073f4551bc5)

## １．Docker Desktopのインストール  
  
以下のサイトを参考にインストールしてください。  
公式のサイトからdmgファイルをダウンロードしてインストールするだけです。  
  
Mac に Docker Desktop をインストール  
https://docs.docker.jp/docker-for-mac/install.html  
  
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
uid=501(user) gid=20(staff)
  
２）Dockerファイルを修正する。  
  
```
cd rfriends_docker  
Dockerファイルの修正  
```
   
Dockerfileのuid,gidを設定してください。  
ENV uid=501  
ENV gid=20    
  
３）イメージの作成および実行を行う。  
  
```
sh rfriends_docker_mac.sh  
... 
rfriends3が使用できます。  
```
Successfully built xxxxxxxxxxxx   
Successfully tagged rfriends3:latest  
  
と表示されたら成功です。  
  
> [!TIP]
> "permission denied"のエラーが出る場合は以下を試してみてください。   
> sudo chmod 666 /var/run/docker.sock  
  
４）rfriends3にアクセスする  
  
ホスト側で以下を実行してください。  
  
ホスト(mac)のIPアドレスに従って、
```
http://IPアドレス:8000
```
と入力するとrfriends3が表示されます。
 
すでに別のrfriends3が動作している場合はポートを変更する必要があります。  
  
rfriends_docker_mac.shの  
phttp='-p 8000:8000'を  
phttp='-p 8001:8000'  
に変更してください。（8001は例です）  
  
変更したら、再び以下を実行してください。  
```  
sh rfriends_docker_mac.sh    
```  
  
５）終了  
```
Terminalでctl-cを2回入力してコンテナを終了させてください。
```
  
終了すると、rfriends3の実行も終了するため、Webアクセスはできなくなります。  
    
以上  
  
  
  

  
  
