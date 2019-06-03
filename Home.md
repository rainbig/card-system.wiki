BT面板安装教程 V2.X
风铃 edited this page 8 days ago · 11 revisions
教程环境为 CentOS7.2
V2.X 代码重构, 与旧版本不兼容, 需要重新安装
安装BT面板
yum install -y wget && wget -O install.sh http://download.bt.cn/install/install.sh && sh install.sh

安装LAMP / LNMP
推荐 PHP7.2(最低要求7.0.0) + MySQL5.7

PHP 5.6.x即将停止安全支持

面板新建网站
进入面板, 网站, 新建

域名: demo.anfaka.com (改成你的)

数据库: MySQL

名称: demo_db (随意设置)
用户名: demo_user (随意设置)
密码: cdMkBaR5Warkkkwm (随意设置)
PHP版本: PHP-72

下载网站源码
cd /www/wwwroot/demo.anfaka.com  #进入网站目录
curl -L -o card_release.tar.gz https://github.com/Tai7sy/card-system/releases/download/2.7/card_release.tar.gz && tar -zxf card_release.tar.gz && \cp -rf card_system_free_dist/. . && rm -rf card_system_free_dist card_release.tar.gz
chmod -R 777 storage/
chmod -R 777 bootstrap/cache/
chmod -R 777 app/Library/Pay/WeChat/logs/ #如果使用了微信支付
修改配置文件
cd /www/wwwroot/demo.anfaka.com  #进入网站目录
php -r "copy('.env.example', '.env');"
进入面板, 文件, 网站目录, 找到 .env, 进行编辑 (或者 vim 直接编辑:)

此处请修改数据库配置文件

DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=demo_db
DB_USERNAME=demo_user
DB_PASSWORD=cdMkBaR5Warkkkwm
构建数据库

cd /www/wwwroot/demo.anfaka.com  #进入网站目录
php artisan key:generate
php artisan migrate:fresh --seed
php artisan cache:clear
面板网站设置
进入面板, 网站, 设置, 网站目录

关闭防跨站攻击(open_basedir), 并设置运行目录为/public

点击保存

重启php, 网站正常访问

注意: 若为Nginx, 请在这一步手动点击伪静态, 配置规则, 参考如下:

location / {
    try_files $uri $uri/ /index.php?$query_string;
}
后台设置
默认账号密码 admin@qq.com/123456, 请及时修改

进入后台 域名/admin

管理中心 - 网站设置 - 常规, 填写 网站地址 与 网站API地址, 保存配置

管理中心 - 支付渠道, 配置你的支付信息

网站安装完毕, 可以开始使用了~

忘记密码后重置
cd /www/wwwroot/demo.anfaka.com  #进入网站目录
php artisan reset:password admin@qq.com 123456
