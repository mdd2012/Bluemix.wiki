# ログインとか
Bluemix 英国サーバーにつなぐ。
```
$ cf api https://api.eu-gb.bluemix.net
Setting api endpoint to https://api.eu-gb.bluemix.net...
OK

API endpoint:   https://api.eu-gb.bluemix.net (API version: 2.40.0)   
Not logged in. Use 'cf login' to log in.
```
ログインしてみる。
```
$ cf login -u hoge@fuga.com -o hoge@fuga.com -s dev
API endpoint: https://api.eu-gb.bluemix.net

Password>
Authenticating...
OK

Targeted org hoge@fuga.com

Targeted space dev



API endpoint:   https://api.eu-gb.bluemix.net (API version: 2.40.0)   
User:           hoge@fuga.com   
Org:            hoge@fuga.com   
Space:          dev   
```
とりあえず　cf ic init。
```
$ cf ic init
Client certificates are being retrieved from IBM Containers...
FAILED
The namespace must be set. Run "cf ic namespace set NAMESPACE" to set the namespace.
```
失敗。namespace設定しろやと言われる。接続する環境ごとに必要なのかも?
```
$ cf ic namespace set mddmactest
mddmactest
```
行けたので、cf ic init をもう一度...
```
$ cf ic init
Client certificates are being retrieved from IBM Containers...
Client certificates are being stored in /Users/hogehoge/.ice/certs/...
Client certificates are being stored in /Users/hogehoge/.ice/certs/containers-api.eu-gb.bluemix.net/2f8d4946-4fb2-4751-9349-e6e1598ff292...
OK
Client certificates were retrieved.

Deleting old configuration file...
Checking local Docker configuration...
Your system was authenticated with the IBM Containers API,
however the local Docker daemon is not reachable to authenticate it
with the IBM Containers registry. You can still run IBM Containers
on the cloud but will not be able to push or pull images.

You can choose from two ways to use the Docker CLI with IBM Containers:

Option 1: This option allows you to use "cf ic" for managing containers on IBM Containers while still using the Docker CLI directly to manage your local Docker host.
	Use this Cloud Foundry IBM Containers plug-in without affecting the local Docker environment:

	Example Usage:
	cf ic ps
	cf ic images

Option 2: Use the Docker CLI directly. In this shell, override the local Docker environment to connect to IBM Containers by setting these variables. Copy and paste the following commands:
	Note: Only Docker commands followed by (Docker) are supported with this option.

 	export DOCKER_HOST=tcp://containers-api.eu-gb.bluemix.net:8443
 	export DOCKER_CERT_PATH=/Users/hogehoge/.ice/certs/containers-api.eu-gb.bluemix.net/2f8d4946-4fb2-4751-9349-e6e1598ff292
 	export DOCKER_TLS_VERIFY=1

	Example Usage:
	docker ps
	docker images

$
```
OKOK  

# Docker imageみてみる
デフォルトのやつが見れた。
```
$ cf ic images
REPOSITORY                                           TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
registry.eu-gb.bluemix.net/ibm-node-strong-pm        latest              ef21e9d1656c        3 weeks ago         528.7 MB
registry.eu-gb.bluemix.net/ibmliberty                latest              2209a9732f35        3 weeks ago         492.8 MB
registry.eu-gb.bluemix.net/ibmnode                   latest              8f962f6afc9a        3 weeks ago         429 MB
registry.eu-gb.bluemix.net/ibm-mobilefirst-starter   latest              5996bb6e51a1        3 weeks ago         770.4 MB
$ 

```
