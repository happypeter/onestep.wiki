购买阿里云 ECS 服务器，上面安装 ubuntu 14.04（16.04 操作也基本一样）。


```sh
# login as root, and create a new user for all the tasks
ssh root@the_ip_of_this_server
adduser peter --ingroup sudo
su peter
cd # go to /home/peter


#################################
#
#  PART 1: 这一部分，和我在本地开发机器上搭建开发环境采用的步骤是完全一样的
#  我的开发机器也是 ubuntu 1204，一般我都喜欢保证本地开发环境和 server
#  上部署环境的高度一致。
#
#################################
 
echo "安装辅助工具" 
sudo apt-get -y install git curl tmux

echo "安装 NVM"
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.6/install.sh | bash

echo ”查看最近的 node 版本"
nvm ls-remove

echo "安装最新版 node“
nvm install v9.2.0


echo  "现在开始安装 nginx 服务器"
sudo apt-get install  -y nginx

echo "安装 mongodb"
sudo apt-get install -y mongodb


#################################
#
#  PART 2: 下面是 haoqicat 项目部署的具体内容
#  但是本部分的内容依然是服务器和开发机上步骤完全一样
#
#################################

本地进入项目 

```
npm run build
```

这样项目根目录下的 build/ 文件夹中就是编译输出，配置文件也就会被编译到里面了。

echo "安装 npm 包依赖”
cd onestep
echo "export NODE_ENV=production 这样 npm 装包会忽略 devDependency"
export NODE_ENV=production
npm i

```


nginx 配置

/etc/nginx/site-enabled/haoqicat.conf

```
server {
  listen 80;
  server_name haoqicat.com;
  gzip on;

  root /home/peter/sites/haoqicat/;
  location / {
    try_files $uri /index.html;
  }
}
```