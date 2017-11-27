Welcome to the composer-and-phinx wiki!
手动安装 Composer

设置系统的环境变量 PATH 并运行安装命令下载 composer.phar 文件：

C:\Users\username>cd C:\bin
C:\bin>php -r "readfile('https://getcomposer.org/installer');" | php
注意： 如果收到 readfile 错误提示，请使用 http 链接或者在 php.ini 中开启 php_openssl.dll 。

在 composer.phar 同级目录下新建文件 composer.bat ：

C:\bin>echo @php "%~dp0composer.phar" %*>composer.bat
关闭当前的命令行窗口，打开新的命令行窗口进行测试：

C:\Users\username>composer -V
Composer version 27d8904

###### phinx 安装及使用
https://tsy12321.gitbooks.io/phinx-doc/content/installation.html

安装

Phinx 可以使用 Composer 进行安装，Composer是一个PHP依赖管理工具。更多信息请访问 Composer 官网。
Phinx 至少需要PHP 5.4 或更新的版本
使用Composer进行安装Phinx：
php composer.phar require robmorgan/phinx
在你项目目录中创建目录 db/migrations ，并给予充足权限。这个目录将是你迁移脚本放置的地方，并且应该被设置为可写权限。
安装后，Phinx 现在可以在你的项目中执行初始化
vendor/bin/phinx init