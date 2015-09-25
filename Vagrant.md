**常用的vagrant命令:**  
`vagrant box add NAME URL    #添加一个box    `  
`vagrant box list            #查看本地已添加的box   `  
`vagrant box remove NAME virtualbox #删除本地已添加的box   `  
`vagrant init NAME          #初始化，实质应是创建Vagrantfile文件    `  
`vagrant up                   #启动虚拟机  `  
`vagrant halt                 #关闭虚拟机  `  
`vagrant destroy              #销毁虚拟机  `  
`vagrant reload               #重启虚拟机    `  
`vagrant package              #当前正在运行的VirtualBox虚拟环境打包成一个可重复使用的box    `  
`vagrant ssh                  #进入虚拟环境    `  

**服务提供者和服务消费者**  
Vagrant工作需要服务提供者和消费者的配合来管理环境配置. 提供者, 像是 VirtualBox, VMWare, Amazon AWS, 和Digital Ocean, 就是你的虚拟环境的宿主.假设这些环境是 VirtualBox 或VMWare, 又或者是,  Amazon亦或Digital Ocean都能方便的部署环境到云端. 
供应者 Provisioners 就是一些帮助你实现环境具体配置的工具软件. 这在管理繁琐的服务器配置方面发挥巨大作用. 有关服务器的配置基本都能被管理起来. 比如说 PHP, PHP Modules, Apache, Git, Vim, databases, logins, Xdebug, 等等. Vagrant最常使用的消费者是 Puppet 和Chef. 使用消费者管理环境配置的优势就是，在以后的环境配置时都可以使用先前的配置模板，不论是部署，发布和生产过程中都可以方面的使用起来.  
**安装Vagrant 插件**   
`vagrant plugin install 插件名称`  