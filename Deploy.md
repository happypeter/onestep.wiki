NOTE: ubuntu1204 in use here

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

### passenger

下面内容需要1G以上的内存，可以考虑使用 [nginx&passenger 的方式](https://github.com/peatio/peatio/blob/master/doc/deploy-ubuntu.md)
```
gem install passenger
### things needed for passenger
sudo  apt-get install libcurl4-openssl-dev  apache2-prefork-dev  libapr1-dev  libaprutil1-dev
passenger-install-apache2-module
```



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