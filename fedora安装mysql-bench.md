对于 Fedora 21：

    $ wget http://dev.mysql.com/get/mysql-community-release-fc21-6.noarch.rpm
    $ sudo yum localinstall mysql-community-release-fc21-6.noarch.rpm

验证"MySQL Tools Community"源是否被安装：

    $ yum repolis enabled

    $ sudo yum install mysql-workbench-community

    $ mysql-workbench

