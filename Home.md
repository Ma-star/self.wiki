# 目录

### 一、开发文档
* Horizon
  + [富文本编辑器wangEditor的使用](富文本编辑器wangEditor的使用)
  + [PyCharm调试Horizon](PyCharm调试Horizon)
  + [pycharm调试nova](pycharm调试nova)
  + [sqlalchemy query简介](sqlalchemy query简介)
  + [windows下的用户开发前的准备工作](windows下的用户开发前的准备工作)
  + [Horizon消息提示“无：xxx" 修改方案](Horizon消息提示“无：xxx" 修改方案)
  + [horizon页面开发](horizon页面开发)
  + [Horizon调试原始js文件](Horizon调试原始js文件)
  + [horizon.forms简介](horizon.forms简介)
  + [horizon.tables简介](horizon.tables简介)
  + [horizon.tab简介](horizon.tab简介)
  + [已存在用户同步](已存在用户同步)
  + [定时器api说明](定时器api说明)
  + [恒天云瘦终端开发](恒天云瘦终端开发)
  + [恒天云中文支持](恒天云中文支持)
  + [cache模块使用(扩展)说明](cache模块使用(扩展)说明)
* Nova
  + [FixedIP VLAN开发说明](FixedIP VLAN开发说明)
  + [nova统计各个节点使用资源](nova统计各个节点使用资源)
  + [Nova network调试说明](Nova network调试说明)
  + [快照优化流程](快照优化流程)
  + [冷迁移过程中“imagenotauthorized”出错分析](冷迁移过程中“imagenotauthorized”出错分析)
  + [虚拟机增量快照方法](虚拟机增量快照方法)
  + [使用nfs进行静态迁移](使用nfs进行静态迁移)
* Keystone
  + [Keystone认证过期token ](Keystone认证过期token )
* Neutron
* Celimeter
* Cinder
* Glance
   +  [恒天云增量快照创建虚拟机过程源码分析](恒天云增量快照创建虚拟机过程源码分析)
* Ironic
   +  [Dell R730 服务器配置远程控制接口iDRAC](Dell R730 服务器配置远程控制接口iDRAC)
   +  [ironic运维文档](ironic运维文档)
   +  [M版ironic-python-agent(ipa)选择系统盘的过程](M版ironic-python-agent(ipa)选择系统盘的过程)
* Ceph
   +  [Ceph下hadoop虚拟机部署文档 ](Ceph下hadoop虚拟机部署文档 )
   +  [Ceph监控部署——calamari ](Ceph监控部署——calamari )
   +  [改进Ceph环境中虚拟机快照的创建流程](改进ceph环境中虚拟机快照的创建流程)
   +  [云硬盘IOPS QoS初步调研](云硬盘iops qos初步调研)
   + [Ceph Cinder 多后端配置方法](ceph cinder 多后端配置方法)
   + [Ceph Nova 多后端配置方法](ceph nova 多后端配置方法)
* Nagios
* OwnCloud
    + [owncloud离线安装](离线安装)
    + [owncloud部署+配置+部分功能修改+插件安装](owncloud部署+配置+部分功能修改+插件安装)
    + [phpstorm远程调试php](phpstorm远程调试php)
    + [OC-DEPLOY-ISO-1部署](oc deploy iso 1部署)
    + [openstack上已存在的用户同步到owncloud](已存在用户同步)
    + [owncloud对外接口文档](owncloud对外接口文档)
    + [Owncloud自定义主题和样式](Owncloud自定义主题和样式)
    + [Onlyoffice-document-server的安装](Onlyoffice document server的安装)
    + [htbox和onlyoffice部署注意事项 ](htbox和onlyoffice部署注意事项 )
    + [htbox开发记录 ](htbox开发记录 )
    + [Htbox登录账号 ](Htbox登录账号 )
    + [htbox3.0部署 ](htbox3.0部署 )
* Mysql
    + [mysql添加允许远程访问的ip](mysql添加允许远程访问的ip)
    + [Mysql dump性能问题解决方案 ](Mysql dump性能问题解决方案 )
   
### 二、部署文档
* 恒天云
   * 部署
        + [恒天云单点认证多区域部署](恒天云单点认证多区域部署)
        + [恒天云3.7.1 远程部署-多台物理服务器]( 恒天云3.7.1 远程部署 多台物理服务器)
        + [恒天云3.7.1 远程部署-AllinOne](恒天云3.7.1 远程部署 allinone )
        + [Nova开启ipv6支持](Nova开启ipv6支持)
   * 升级
        + [rsync使用](rsync使用)
        + [已有ceph存储环境升级至hty3.8.1以后版本,所需操作](已有ceph存储环境升级至hty3.8.1以后版本,所需操作)
        + [升级内核后出现关于staging模块的warning](升级内核后出现关于staging模块的warning)
        + [使用基于包管理的ISO升级流程](update)
* 教育云
   * 部署
        + [教育云3.2部署配置](教育云3.2部署配置)
   * 升级
      + [教育云升级(V3.0-V3.1)](教育云版本升级（v3.0 v3.1） )
      + [教育云升级(V3.1-V3.2)](教育云升级(v3.1 v3.2) )
      + [教育云升级(V3.2-V3.2.1)](教育云升级（v3.2 v3.2.1）)
* OpenStack部署
* 高可用部署
 + [恒天云高可用](恒天云高可用)
 + [NTP时间同步（高可用版本）](Ntp时间同步)
 + [恒天云平台使用keepalived实现虚拟机的热备](恒天云平台使用keepalived实现虚拟机的热备)
 + [主从数据库同步高可用](主从数据库同步高可用)
* 恒天云日志采集系统的部署
 + [根据Logstassh+ElasticSearch+Kibana安装包制作ELK镜像](根据logstassh+elasticsearch+kibana安装包制作elk镜像)
 + [基于Openstack的日志采集系统的安装文档](基于Openstack的日志采集系统的安装文档)
 + [在ELK虚拟机中集成日志邮件报警功能](在ELK虚拟机中集成日志邮件报警功能)
 + [日志采集系统的使用文档](日志采集系统的使用文档)
 + [ElasticSearch查询接口](Elasticsearch查询接口)
 + [恒天云日志采集系统高可用方案](恒天云日志采集系统高可用方案)
 + [ELK虚拟机压力测试](ELK虚拟机压力测试)
* 恒天云集成M版neutron的部署
 + [集成M版neutron的手动安装文档](集成M版neutron的手动安装文档)
 + [集成M版neutron的手动部署文档](集成M版neutron的手动部署文档)
 + [集成M版neutron的手动配置文档](集成M版neutron的手动配置文档)
 + [集成M版neutron的自动化安装配置文档](集成M版neutron的自动化安装配置文档)
 + [集成M版neutron各服务及架构介绍](集成M版neutron各服务及架构介绍)
 + [LBaas负载均衡服务](LBaas负载均衡服务)
 + [集成M版neutron运维手册](集成M版neutron运维手册)
 + [集成M版neutron优化文档](集成M版neutron优化文档)
 + [物理机配置vpn部署文档](物理机配置vpn部署文档)

### 三、运维文档
* ISO
  + [iso制作](iso制作)
  + [Bitlocker优盘windows加解密 ubuntu解密](Bitlocker优盘windows加解密 ubuntu解密)
* 虚拟化

  + [虚拟机镜像(模板)](vm-images.md)
  + [虚拟机镜像(模板)生成](build-vm-images.md)
  + [通过命令行制作镜像](使用命令行制作镜像)
  + [windows xp开启内存监控](windows xp开启内存监控)
  + [centos镜像制作 ](Centos镜像制作)
  + [Centos ssh端口配置](Centos ssh端口的修改)
  + [虚拟机磁盘手动升级——修改数据库方式](虚拟机磁盘手动升级——修改数据库方式)
  + [centos虚拟机启动后无ip问题解决方案](centos虚拟机启动后无ip问题解决方案)
  + [在openstack中通过libvrit启动虚拟机](在openstack中通过libvrit启动虚拟机)
  + [libvirt 进程阻塞](libvirt 进程阻塞)
  + [使用命令行制作镜像](使用命令行制作镜像)
  + [关于云平台关机是否释放资源的配置说明](关于云平台关机是否释放资源的配置说明)
  + [Windows系统虚拟机内存超过阀值问题](Windows系统虚拟机内存超过阀值问题)
  + [物理机转虚拟机(P2V)操作手册](物理机转虚拟机(P2V)操作手册)
  + [Hyper v安装和迁移](Hyper v安装和迁移)
  + [Hyper v迁移优化方案](Hyper v迁移优化方案)
  + [kvm迁移方案](kvm迁移方案)
  + [虚拟机xml文件修改生效方法](虚拟机临时从其他镜像启动的方法)
  + [自动回收硬盘空间](自动回收硬盘空间)
* 网络
     + [虚拟机网络丢失](虚拟机网络丢失)
     + [IP丢失问题调查报告](鑫合汇ip丢失问题调查报告 )
     + [INTER i40e网卡升级说明](INTER i40e网卡升级说明)
     + [Floating IP解绑失败](Floating IP解绑失败)
     + [恒天云FixIP网络模式高可用VIP实现方案](恒天云FixIP网络模式下，高可用VIP实现方案)
     + [恒天云flatDHCP网络模式fixIP实现方案](恒天云flatDHCP网络模式fixIP实现方案)
* 服务器安装
  + [HP服务器](Hp服务器)
  + [Ubuntu14.04.1服务器](Ubuntu14.04.1服务器)
  + [ThinkServer无法启动Ubuntu引导](解决方案：thinkserver-rd650无法启动ubuntu引导)
  + [硬件优化文档](硬件优化文档)
* U盘加密
  + [bitlocker U盘加密解密](bitlocker U盘加密解密)
* ceph
   + [ceph pgs inconsistent错误处理](ceph pgs inconsistent)
   + [CEPH集群更换OSD硬盘说明文档](CEPH集群更换OSD硬盘说明文档)
   + [Ceph mon节点宕机节点过多修复](Ceph mon节点宕机节点过多修复)
* 高可用
   + [主从数据库数据不同步问题修复](主从数据库数据不同步问题修复)
   + [主从数据库数据是否一致检查/修复](主从数据库数据是否同步检查)
* 宕机日志分析
   + [kdump参考资料](kdump)

### 四、测试文档
* writeback
  + [writeback测试文档](writeback测试文档)
* vmware
  + [恒天云集成vcenter对外API调研报告](恒天云集成vcenter对外API调研报告)
* syslog时间跳变
  + [syslog时间跳变](syslog时间跳变)
* collectd
  + [collectd数据采集总结](collectd数据采集总结)
* smartmontools
  + [smartmontools](smartmontools)

### 五、管理文档

### 六、知识分享
* Horizon
* Nova
    + [虚拟机快速扩容](虚拟机快速扩容)
    + [current-node-resource功能解析](current-node-resource功能解析)
    + [cpu-model功能分析](cpu-model功能分析)
    + [本地扩容云主机](本地扩容云主机)
    + [获取磁盘disk实际使用大小](获取磁盘disk实际使用大小)
    + [恒天云虚拟机迁移代码分析](恒天云虚拟机迁移代码分析)
* Keystone
* Neutron
* Celimeter
* Cinder
* Glance
    + [修改glance存储目录](修改glance存储目录)
* Ironic
* Ceph
* Nagios
* KVM
* Linux
   + [Linux networking ](Linux networking )
* QEMU
   + [qemu-guest-agent安装使用说明](qemu-guest-agent安装使用说明)

注意：
> 1、#TODO

> 2、#TODO

> 3、#TODO


