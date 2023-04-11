现象是：
本地clone没有问题，服务器克隆出了问题。
账号确认了没问题。
也可以克隆其他项目

最终根据stackflow 得出方案：
由于账号密码都失效了，导致问题出现。最后使用账号和密码拼接的方式clone没有出问题了

解决方案是：https://username:password@XXX.git .

%配置记住用户验证信息
git config --global credential.helper store
设置局部用户名和密码
$ git config user.name “freedom”
$ git config user.password “123456”
$ git config user.email “1548429568@qq.com”
设置全局
$ git config --global user.name 用户命
$ git config --global user.name freedom
$ git config --global user.password 密码
查看配置信息
$ git config --list