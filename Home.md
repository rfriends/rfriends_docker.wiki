## dockerでrfriends3の実行環境を作成してラジオ番組を録音する   
   
　rfriendsがどんなものか試してみたい方のためにdocker環境用に作成しました。 
  
　dockerに関しては初心者ですので、突っ込みどころ満載だと思います。  
  
![スクリーンショット 2025-01-19 065455](https://github.com/user-attachments/assets/c03a2b48-7994-4006-a776-d1eec984b745)

## １．docker環境構築  
  
環境別に記述しています。  
  
### 1.1 Docker Engine    
  
https://github.com/rfriends/rfriends_docker/wiki/engine  
  
### 1.2 Docker desktop for Windows  
  
https://github.com/rfriends/rfriends_docker/wiki/windows  
  
### 1.3 Docker desktop for macOS  
  
https://github.com/rfriends/rfriends_docker/wiki/macOS  
  
## ２．使用方法
  
使用法については、マニュアルおよびチュートリアルを参考にしてください。  
[マニュアル](https://github.com/rfriends/rfriends3/wiki)  
[チュートリアル](https://github.com/rfriends/rfriends3/wiki/%EF%BC%90%EF%BC%90%EF%BC%8E%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB)  
  
  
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
vi crontab.bak   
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
  
  
  
