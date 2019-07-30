在`v1.0.12-alpha12`版本之后的镜像，加入了预置的ssh key，支持SSH/SCP自动登录。

## 设置主机的密钥

下载下面链接里的ssh密钥（`id_rsa`），放置在`~/.ssh`目录下，文件读写权限需为`600`或`640`，否则ssh客户端会拒绝使用该文件；

https://github.com/aidingnan/rockbian/tree/master/keys

该方法仅支持主机设置一个密钥；如果需要主机支持多密钥请自行Google SSH配置；

## 屏蔽主机身份确认yes/no选项

在使用ssh或者scp命令时加入`-o "StrictHostKeyChecking no"`选项；

例如：

```
ssh -o "StrictHostKeyChecking no" root@169.254.NN.NN ls -sail
scp -o "StrictHostKeyChecking no" 当前目录某文件名 root@169.254.NN.NN:~
```