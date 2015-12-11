#### 启动 server 方法<br />
`python service/service_handler.py`

#### 修改 conf/config.py 示例
* icon、二维码图片、apk、ipa 等下载链接 domain <br />
`DF_DOMAIN = "dogfood.internal.com:8000"`<br /><br />
* apk 包存放路径<br />
`APKS_DIR = "/home/data/android"` <br /><br />
* ipa 存放路径<br />
`IPAS_DIR = "/home/data/ios"` <br /><br />
* mongodb host<br />
`MONGO_LIST = ["100.0.0.1:27017","100.0.0.1:27018"]`<br /><br />
* mongodb replicaset<br />
`MONGO_REPL_SET = "rs0"` <br /><br />