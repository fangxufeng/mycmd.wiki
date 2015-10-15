 最常用的命令有：  
drush help （查看命令帮助）  
drush cc （清缓存）  
drush cron （运行cron）  
drush dl 模块名 （下载模块，如果你有modules/contrib，那么默认就下载到这里，直接是已经解压缩的文件夹哦！）  
drush en 模块名 （启用模块）  
drush dis 模块名 （卸载模块）
drush fl （列出所有feature，如果启用了features模块）  
drush fr feature名 （revert feature）  

# windows 上安装配置drush
**方法一：使用windows ZIP包**  
[Windows Zip Package](https://github.com/drush-ops/drush/releases/download/7.0.0/windows-7.0.0.zip)  
配置系统环境变量path；
C:\Program Files (x86)\windrush\vendor\drush\drush；C:\Program Files (x86)\windrush\tools\bin    
**注意** 还需天津php和mysql的环境变量，如C:\xampp\php；C:\xampp\mysql\bin；  
**方法二：**  
     1. 下载安装[composer]( https://getcomposer.org/Composer-Setup.exe), 安装目录为C:\Users\[yourusername]\AppData\Roaming\Composer；在命令提示符下 输入composer -V 如果显示版本号表示成功；  
     1. 安装drush `composer global require drush/drush:dev-master`  ;在命令提示符下 输入drush status;如果没有享受信息需要配置系统环境path变量 C:/Users/[user name]/AppData/Roaming/Composer/vendor/drush/drush；  
     1. 下载安装LibArchive 、GZip、 WGet
         *  LibArchive: http://gnuwin32.sourceforge.net/packages/libarchive.htm
         * GZip: http://gnuwin32.sourceforge.net/packages/gzip.htm
         * WGet: http://gnuwin32.sourceforge.net/packages/wget.htm
       修改环境变量，增加路径 C:\Program Files (x86)\GnuWin32\bin  
**资料参考**
 1. https://vikrantblog.wordpress.com/2015/03/24/installing-drush-7-on-windows/
 1. http://drupalchina.cn/node/5599
 1. http://docs.drush.org/en/master/install/
 1. https://www.drupal.org/node/594744
    