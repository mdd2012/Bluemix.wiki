# Windowsに入れたvagrant+centOS6.5にAnsible入れる
本当はCentOS7に入れたいところだが、ひとまず手元にvagrant+centOS6.5しかないので そこにAnsible入れてみる。
参考は、「Ansible入門」(kindle本)

# インストール
## EPELの設定
まずは、EPELの設定が必要らしい。<br>
http://qiita.com/muniere/items/6c4923a070cbbd824f39<br>
「CentOSにEPELリポジトリを追加する」<br>
さすがQiia、そのものずばりの記事がありました。手順に従って設定してみた。
```
$ sudo yum -y install yum-priorities
```
## 

  