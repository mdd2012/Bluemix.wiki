# inventryファイルを作る
カレントディレクトリーに"inventory"というファイルを作って、BluemixのインスタンスのパブリックIPを記載
```
xx.xx.xx.xx
```
# Ansibleの稼動確認
稼動確認として、Bluemixの仮想マシンにibmcloudユーザーで入って、uptimeコマンドを投げてみる。
```
$ ansible all -m command -a "uptime" -i inventory --private-key=XXXXXXX.pem -u ibmcloud
xxx.xxx.xxx.xxx | success | rc=0 >>
 14:32:50 up 6 min,  3 users,  load average: 0.00, 0.08, 0.05
```
とりあえず動いたらしい。

