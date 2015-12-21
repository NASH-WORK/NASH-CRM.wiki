Welcome to the nashCrm wiki!

nashCrm
Nash-CRM

环境要求:php5.2,Mysql5.0
表结构:crm.sql

安装教程：

第一步：把php文件拷贝到www目录下；
第二步：把crm.sql文件导入到mysql数据库中；
第三步：修改app/config(config-dev)/config.php文件里的数据库信息和目录信息，

项目说明：

app：后台逻辑处理部分
crm：前端页面部分
database：数据库模块
framework：后台基础框架

特别说明：

app/index.php为入口文件，控制着加载不同的配置文件，以满足开发&生产环境的快速切换

特别感谢：

@ 此CRM系统的静态页面基于materializecss构建，在此特别感谢materializecss开发者提供相关框架
@ 此系统在纳什空间中被广泛的使用，并且相关人员积极给出建议，在此表示十分感谢他们的积极参与

enjoy～～
