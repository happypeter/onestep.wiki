NOTE: 下面的内容基本上是在 ubuntu1204 下的操作，部分内容针对 ubuntu1404 做了更新，后续开发咱们都用1404了

创建新用户

```
adduser peter --ingroup sudo
```

### install ruby with rbenv

- <http://happycasts.net/episodes/38>

### mediainfo 是用来得到视频时长，长宽比等数据的

```
sudo apt-get install mediainfo
```
  

### rmagick

直接 bundle 的时候 rmagick 这个 gem 装不上，在 ubuntu14.04/12.04 系统上，执行

```
sudo apt-get install graphicsmagick-libmagick-dev-compat
sudo apt-get install libmagickcore-dev
sudo apt-get install  libmagickwand-dev
```

或者试试这个

```
sudo apt-get install imagemagick
```

不管怎么装，保证 rmagick 能装上就行了

### 安装 nginx

安装需要的密钥：

<!-- Phusion's PGP key to verify packages -->

    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 561F9B9CAC40B2F7


让 apt-get 支持 https

    sudo apt-get install apt-transport-https ca-certificates
    sudo add-apt-repository 'deb https://oss-binaries.phusionpassenger.com/apt/passenger trusty main'
    sudo apt-get update

安装 nginx 和 passenger，注意这样安装，就不用执行 `passenger-install-nginx-module` 了

    sudo apt-get install nginx-extras passenger


配置 nginx 和 passenger

find the following lines, and uncomment them:

    passenger_root /usr/lib/ruby/vendor_ruby/phusion_passenger/locations.ini;
    passenger_ruby /usr/bin/ruby;

update the second line to read:

    passenger_ruby /home/deploy/.rbenv/shims/ruby;

create symlink for conf


    sudo ln -s /home/peter/onestep/config/nginx.conf /etc/nginx/sites-available/onestep.conf
    sudo rm /etc/nginx/sites-available/default
    sudo service nginx reload

### mysql

```
sudo apt-get install mysql-server
```
edit `database.yml` to set the mysql password there

```
rake db:create RAILS_ENV=production
mysql -uroot -pMYPASSWORD onestep_production<onestep_production.sql
```

### uploads
need to cp public/uploads