## Application Cache
本地缓存应用所需的文件
Manifest文件
Application Cache的浏览器事件

特点：
* manifest文件有变化才更新
* 一次必须更新manifest中的所有文件
* 下次才生效

会有更新延迟和更新失败的情况

## Local Storage Session Storage
键值对存储数据

## Web SQL
关系数据库 通过SQL语句访问
  * 浏览器的本地数据库
    占用资源少、处理速度快
  * 三个核心方法
    * openDatabase：使用现有数据库或新建
    * transaction：事物提交或回滚
    * executeSql：执行真是的SQL查询
## IndexDB
索引数据库

IOS上对离线应用支持最好