
/home： 相当于windows的用户目录 
        系统默认的用户家目录，新增用户账号时，用户的目录都存放在此目录下。方便用户存放数据；

/var：  类似于windows的Temp目录 放置系统执行过程中经常变化的文件；可以存放数据库文件
        如随时更改的日志文件 /var/log，/var/log/message：
         所有的登录文件存放目录，
        /var/spool/mail： 邮件存放的目录， /var/run: 程序或服务启动

/etc： 相当于windows的system目录，系统配置文件存放的目录。
       重要的配置文件有/etc/inittab、/etc/fstab、/etc/init.d、/etc/X11、/etc/sysconfig、/etc/xinetd.d修改配置文件之前记得备份。
        注：/etc/X11存放与x windows有关的设置。

/usr： 相当于windows的Program Files目录 应用程序存放目录，
       /usr/bin 存放应用程序， 
       /usr/share 存放共享数据，
       /usr/lib 存放不能直接运行的，却是许多程序运行所必需的一些函数库文件。
       /usr/local:存放软件升级包。/usr/share/doc: 系统说明文件存放目
