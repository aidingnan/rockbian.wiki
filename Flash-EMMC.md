使用Rockchip的rkusb刷机，可以使用`rkdeveloptool`或者`upgrade_tool`；本文档使用`rkdeveloptool`为例。

在本项目的release里找到最新的release，刷机需要的文件有三个：

- `rk3328_loader_vN.NN.NNN.bin`，例如`rk3328_loader_v1.16.250.bin`
- `rk3328-backus-emmc-8g-XXXXXXX.img`，例如`rk3328-backus-emmc-8g-8a10e84.img`
- `vol.img.zst`

第一个文件是`rkusb`预载入内存的loader；第二个文件是emmc头部32M的内容合并在一起，包括分区表，`idbloader`，`uboot`, `trust`等等；第三个文件是文件系统，以zstd格式压缩，需要安装`zstd`包，使用`unzstd`命令解压获得`vol.img`文件。

```
unzstd -k vol.img.zst
sudo rkdeveloptool db rk3328_loader_v1.16.250.bin
sudo rkdeveloptool wl 0x00 rk3328-backus-emmc-8g-8a10e84.img
sudo rkdeveloptool wl 0x10000 vol.img
sudo rkdeveloptool rd
``` 

在本项目的release中前面两个文件基本上不会更新；大部分release只会更新第三个文件，所以每次只下载该文件即可。

前面两个文件可以在`v1.0.10-alpha10` release下载：

https://github.com/aidingnan/rockbian/releases/tag/v1.0.10-alpha10