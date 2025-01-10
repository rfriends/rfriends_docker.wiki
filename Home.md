## dockerで「rfriendsでラジオ録音」rfriends3 版   
  
　本来、rfriendsはdocker向きではありません。当然ですが、終了すると設定や録音データはすべて消えます。docker環境がある人でrfriendsがどんなものか試してみるにはいいかも。おまけで、ホスト共有を使ってデータが消えないようにする設定も記述する予定です。  
  
　dockerに関しては初心者ですので、突っ込みどころ満載だと思います。  
  
## １．docker環境  
  
　docker環境に関しては構築済みを前提に話を進めます。  
　以下のサイトが大変参考になります。私はパターン1を実行しました。  

> [!TIP]
> Ubuntu で Docker のインストール  
> https://qiita.com/tf63/items/c21549ba44224722f301    
   
## ２．実行  
  
　Dockerイメージの作成から実行まで。  
  
１）Dockerfile  
  
Dockerfileをダウンロードする。これはubuntu 22.04にrfriends3をインストールして実行するDockerfileです。Dockerfileと同じ場所にstart.shを置いてください。  
   
```
$ cd ~/  
$ sudo apt-get -y install git  
$ git clone https://github.com/rfriends/rfriends_docker.git  
```  

２）Dockerイメージの作成  

　実行には時間がかかります。  
  
```
# cd rfriends_docker  
# docker build -t rfriends3:latest Dockerfile  
Successfully built xxxxxxxxxxxx   
Successfully tagged rfriends3:latest  
```

と表示されたら成功です。  
  
アクセスエラーが出るときは以下を行って、再度実行してください。
```
$ sudo chmod 666 /var/run/docker.sock
```
  
３）Dockerイメージ一覧を確認  
```
$ docker images  
REPOSITORY TAG IMAGE ID CREATED SIZE   
rfriends3  
```
４）Dockerコンテナの起動  
  
ホスト側で以下を実行してください。  
  
```
$ sudo docker run --rm -it rfriends3:latest  
```

５）rfriendsの実行  
  
ホスト側のブラウザで、
```
http://172.17.0.2:8000
```
と入力するとrfriends3が表示されます。  
  
まずは、ヘルプ->システム更新でrfriends3を最新にしてください。  
172.17.0.2はコンテナのIPアドレスです。  
  
６）終了  
```
ctl-cでビルトインサーバを終了させた後
$ exit  
```
設定したデータや録音データはすべて消えます。  
  
  
## ３．データ保存  

　共有フォルダを設定することによりこの制限はなくなります。  
  
後日、その方法について記述します。  
  
## ４．その他  
  
　Dockerは同一環境の再現という意味ではとても有用だと感じました。そういう用途のものなので当然ですが。  
  
   
  
以上  
  
  
  
