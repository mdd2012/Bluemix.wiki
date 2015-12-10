# Windowsに入れたvagrant+centOS6.5にAnsible入れる
本当はCentOS7に入れたいところだが、ひとまず手元にvagrant+centOS6.5しかないので そこにAnsible入れてみる。
参考は、「Ansible入門」(kindle本)

# インストール
## EPELの設定
まずは、EPELの設定が必要らしい。<br>
http://qiita.com/muniere/items/6c4923a070cbbd824f39<br>
「CentOSにEPELリポジトリを追加する」<br>
さすがQiia、そのものずばりの記事がありました。手順に従って設定してみた。

ちなみに、viコマンドはVagrantのCentOS6.5にTeraTERMで入らないと画面が崩れた...  
コマンドプロンプトのvagrant sshだと、viはイマイチだった。  
Windowsめー...  

## yumでAnsible入れる
EPELリポジトリを設定したら、yumコマンドでAnsibleを入れてみる
```
$ sudo yum install ansible
Loaded plugins: fastestmirror, priorities
Repository 'updates': Error parsing config: Error parsing "gpgcheck = '2'": invalid boolean value
Repository 'extras': Error parsing config: Error parsing "gpgcheck = '2'": invalid boolean value
Repository 'centosplus': Error parsing config: Error parsing "gpgcheck = '2'": invalid boolean value
Repository 'contrib': Error parsing config: Error parsing "gpgcheck = '2'": invalid boolean value
Loading mirror speeds from cached hostfile
 * base: mirror.fairway.ne.jp
 * epel: ftp.kddilabs.jp
base                                                                             | 3.7 kB     00:00
Setting up Install Process
Resolving Dependencies
--> Running transaction check
---> Package ansible.noarch 0:1.9.4-1.el6 will be installed
--> Processing Dependency: sshpass for package: ansible-1.9.4-1.el6.noarch
--> Processing Dependency: python-simplejson for package: ansible-1.9.4-1.el6.noarch
--> Processing Dependency: python-setuptools for package: ansible-1.9.4-1.el6.noarch
--> Processing Dependency: python-paramiko for package: ansible-1.9.4-1.el6.noarch
--> Processing Dependency: python-keyczar for package: ansible-1.9.4-1.el6.noarch
--> Processing Dependency: python-jinja2 for package: ansible-1.9.4-1.el6.noarch
--> Processing Dependency: python-httplib2 for package: ansible-1.9.4-1.el6.noarch
--> Processing Dependency: python-crypto2.6 for package: ansible-1.9.4-1.el6.noarch
--> Processing Dependency: PyYAML for package: ansible-1.9.4-1.el6.noarch
--> Running transaction check
---> Package PyYAML.x86_64 0:3.10-3.1.el6 will be installed
--> Processing Dependency: libyaml-0.so.2()(64bit) for package: PyYAML-3.10-3.1.el6.x86_64
---> Package python-crypto2.6.x86_64 0:2.6.1-2.el6 will be installed
---> Package python-httplib2.noarch 0:0.7.7-1.el6 will be installed
---> Package python-jinja2.x86_64 0:2.2.1-2.el6_5 will be installed
--> Processing Dependency: python-babel >= 0.8 for package: python-jinja2-2.2.1-2.el6_5.x86_64
---> Package python-keyczar.noarch 0:0.71c-1.el6 will be installed
--> Processing Dependency: python-pyasn1 for package: python-keyczar-0.71c-1.el6.noarch
--> Processing Dependency: python-crypto for package: python-keyczar-0.71c-1.el6.noarch
---> Package python-paramiko.noarch 0:1.7.5-2.1.el6 will be installed
---> Package python-setuptools.noarch 0:0.6.10-3.el6 will be installed
---> Package python-simplejson.x86_64 0:2.0.9-3.1.el6 will be installed
---> Package sshpass.x86_64 0:1.05-1.el6 will be installed
--> Running transaction check
---> Package libyaml.x86_64 0:0.1.3-4.el6_6 will be installed
---> Package python-babel.noarch 0:0.9.4-5.1.el6 will be installed
---> Package python-crypto.x86_64 0:2.0.1-22.el6 will be installed
---> Package python-pyasn1.noarch 0:0.0.12a-1.el6 will be installed
--> Finished Dependency Resolution

Dependencies Resolved

========================================================================================================
 Package                        Arch                Version                     Repository         Size
========================================================================================================
Installing:
 ansible                        noarch              1.9.4-1.el6                 epel              1.7 M
Installing for dependencies:
 PyYAML                         x86_64              3.10-3.1.el6                base              157 k
 libyaml                        x86_64              0.1.3-4.el6_6               base               52 k
 python-babel                   noarch              0.9.4-5.1.el6               base              1.4 M
 python-crypto                  x86_64              2.0.1-22.el6                base              159 k
 python-crypto2.6               x86_64              2.6.1-2.el6                 epel              513 k
 python-httplib2                noarch              0.7.7-1.el6                 epel               70 k
 python-jinja2                  x86_64              2.2.1-2.el6_5               base              466 k
 python-keyczar                 noarch              0.71c-1.el6                 epel              219 k
 python-paramiko                noarch              1.7.5-2.1.el6               base              728 k
 python-pyasn1                  noarch              0.0.12a-1.el6               base               70 k
 python-setuptools              noarch              0.6.10-3.el6                base              336 k
 python-simplejson              x86_64              2.0.9-3.1.el6               base              126 k
 sshpass                        x86_64              1.05-1.el6                  epel               19 k

Transaction Summary
========================================================================================================
Install      14 Package(s)

Total download size: 6.0 M
Installed size: 29 M
Is this ok [y/N]: y
Downloading Packages:
(1/14): PyYAML-3.10-3.1.el6.x86_64.rpm                                           | 157 kB     00:03
(2/14): ansible-1.9.4-1.el6.noarch.rpm                                           | 1.7 MB     00:04
(3/14): libyaml-0.1.3-4.el6_6.x86_64.rpm                                         |  52 kB     00:01
(4/14): python-babel-0.9.4-5.1.el6.noarch.rpm                                    | 1.4 MB     00:09
(5/14): python-crypto-2.0.1-22.el6.x86_64.rpm                                    | 159 kB     00:01
(6/14): python-crypto2.6-2.6.1-2.el6.x86_64.rpm                                  | 513 kB     00:02
(7/14): python-httplib2-0.7.7-1.el6.noarch.rpm                                   |  70 kB     00:00
(8/14): python-jinja2-2.2.1-2.el6_5.x86_64.rpm                                   | 466 kB     00:01
(9/14): python-keyczar-0.71c-1.el6.noarch.rpm                                    | 219 kB     00:01
(10/14): python-paramiko-1.7.5-2.1.el6.noarch.rpm                                | 728 kB     00:04
(11/14): python-pyasn1-0.0.12a-1.el6.noarch.rpm                                  |  70 kB     00:00
(12/14): python-setuptools-0.6.10-3.el6.noarch.rpm                               | 336 kB     00:03
(13/14): python-simplejson-2.0.9-3.1.el6.x86_64.rpm                              | 126 kB     00:00
(14/14): sshpass-1.05-1.el6.x86_64.rpm                                           |  19 kB     00:00
--------------------------------------------------------------------------------------------------------
Total                                                                   165 kB/s | 6.0 MB     00:37
Running rpm_check_debug
Running Transaction Test
Transaction Test Succeeded
Running Transaction
  Installing : python-crypto-2.0.1-22.el6.x86_64                                                   1/14
  Installing : python-paramiko-1.7.5-2.1.el6.noarch                                                2/14
  Installing : sshpass-1.05-1.el6.x86_64                                                           3/14
  Installing : python-setuptools-0.6.10-3.el6.noarch                                               4/14
  Installing : python-crypto2.6-2.6.1-2.el6.x86_64                                                 5/14
  Installing : python-simplejson-2.0.9-3.1.el6.x86_64                                              6/14
  Installing : python-httplib2-0.7.7-1.el6.noarch                                                  7/14
  Installing : python-pyasn1-0.0.12a-1.el6.noarch                                                  8/14
  Installing : python-keyczar-0.71c-1.el6.noarch                                                   9/14
  Installing : libyaml-0.1.3-4.el6_6.x86_64                                                       10/14
  Installing : PyYAML-3.10-3.1.el6.x86_64                                                         11/14
  Installing : python-babel-0.9.4-5.1.el6.noarch                                                  12/14
  Installing : python-jinja2-2.2.1-2.el6_5.x86_64                                                 13/14
  Installing : ansible-1.9.4-1.el6.noarch                                                         14/14
  Verifying  : PyYAML-3.10-3.1.el6.x86_64                                                          1/14
  Verifying  : python-babel-0.9.4-5.1.el6.noarch                                                   2/14
  Verifying  : python-keyczar-0.71c-1.el6.noarch                                                   3/14
  Verifying  : libyaml-0.1.3-4.el6_6.x86_64                                                        4/14
  Verifying  : python-pyasn1-0.0.12a-1.el6.noarch                                                  5/14
  Verifying  : python-httplib2-0.7.7-1.el6.noarch                                                  6/14
  Verifying  : python-simplejson-2.0.9-3.1.el6.x86_64                                              7/14
  Verifying  : ansible-1.9.4-1.el6.noarch                                                          8/14
  Verifying  : python-jinja2-2.2.1-2.el6_5.x86_64                                                  9/14
  Verifying  : python-crypto-2.0.1-22.el6.x86_64                                                  10/14
  Verifying  : python-crypto2.6-2.6.1-2.el6.x86_64                                                11/14
  Verifying  : python-paramiko-1.7.5-2.1.el6.noarch                                               12/14
  Verifying  : python-setuptools-0.6.10-3.el6.noarch                                              13/14
  Verifying  : sshpass-1.05-1.el6.x86_64                                                          14/14

Installed:
  ansible.noarch 0:1.9.4-1.el6

Dependency Installed:
  PyYAML.x86_64 0:3.10-3.1.el6                       libyaml.x86_64 0:0.1.3-4.el6_6
  python-babel.noarch 0:0.9.4-5.1.el6                python-crypto.x86_64 0:2.0.1-22.el6
  python-crypto2.6.x86_64 0:2.6.1-2.el6              python-httplib2.noarch 0:0.7.7-1.el6
  python-jinja2.x86_64 0:2.2.1-2.el6_5               python-keyczar.noarch 0:0.71c-1.el6
  python-paramiko.noarch 0:1.7.5-2.1.el6             python-pyasn1.noarch 0:0.0.12a-1.el6
  python-setuptools.noarch 0:0.6.10-3.el6            python-simplejson.x86_64 0:2.0.9-3.1.el6
  sshpass.x86_64 0:1.05-1.el6

Complete!
```
入った
```
$ ansible --version
ansible 1.9.4
  configured module search path = None
```

  