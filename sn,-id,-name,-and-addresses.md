本文档描述在rockbian系统中使用的序列号，ID，设备命名和IP地址约定。

## Serial Number

rockbian硬件有一颗Microchip/Atmel atecc608a cryptoauth芯片。该芯片提供一个72 bits/9 bytes的唯一序列号；其中前面两个byte和最后一个byte的值固定，其余6 bytes/48 bits不同。

```
01 23 xx xx xx xx xx xx ee
```

该号码称为设备的序列号，签署在设备证书内。与云端通讯采用该序列号作为设备标识。

## User Serial Number

用户序列号从Serial Number派生。其设计要求包括：

1. 使用更大的编码空间缩短完整序列号的长度；
2. 编码字母表（alphabet）便于识别，避免混淆；
3. 包含四位数字短码，用于设备命名，减少命名冲突；
4. 四位数字短码可以分成两个数字，作为IP地址的最后两个字节，例如8848可以对应IP地址`xx.xx.88.48`
5. 四位数字的第一个数字不可以是`0`，避免手写时丢失；
6. 编码本身包含标记说明该编码是基于ecc芯片序列号编码的，便于未来扩展；

该编码称为设备的用户序列号（User Serial Number, USN）。

USN格式定义如下：

```
NNNN-EXXX-XXXX
```

其中N为数字，E是ECC标记，其余7个字符是alphabet中的字符。

编码规则如下：

1. 取SN中间的不同部分，48未；
2. 分成高13位和低35位；
3. 高13位对应的数字（整数）除以96，得到商`q`和余数`r`；13位数字的最大值是8191，所以q的范围是[0..85]，r的范围是[0..95]；
4. 取`q + 10`的十进制表示作为编码的最初两位，记为`H0`；
5. 取`r + 3`的十进制表示作为编码的次两位，记为`H1`；
6. 低35位，每5位分一组，共7组，每组对应一个Alphabet字符；

最后，由数字短码，标记，编码字符和分隔符构成完整的USN编码；例如：

```
sn: 0123ff05f0ceefb6ee
usn: 9503-EXYM-535W 
```

其中9503是设备的数字短码，E是编码类型标记，表示该USN从ec芯片生成；

在向用户显示完整硬件序列号的地方都使用USN格式，包括UI显示，设备或外包装印刷，USB描述符，蓝牙设备信息服务（DIS）等。

> EC故障设备
>
> 对于EC芯片发生故障的设备，初始化时产生一个48 bit随即数据作为USN，但是其中的编码类型标记记录为`U`，而不是`E`。

## hostname

在`hostname`中使用前缀，分隔符和数字短码，前缀暂定为`pan`，完整的hostname格式成为`pan-9503`。

在`hostname`中添加短码是为了避免在mDNS, llmnr等服务中有效减少命名冲突。

## machine-id

`dbus`依赖`machine-id`，`machine-id`要求为32字符HEX格式的唯一或随即数；rockbian使用USN的sha256，截取头部所需长度作为`machine-id`。

## IP Address

rockbian目前采用Link Local方式配置USB Ethernet Gadget的IP地址；另一个可选的方式是选择内网地址+DHCP服务，但不提供gateway和dns。

采用Link Local的方式优点在于网段不会冲突，缺点是该网段地址`169.254.xx.xx`不容易记住；采用内网地址+DHCP服务的方式要确保：

1. 网段尽可能不要冲突
2. 避免设备因检查到以太网而修改路由表造成internet服务中断

IPv4的地址使用USN的短码，其中`H0`的范围是[10..95]，`H1`的范围是[3..98]；例如短码为9503的设备，其IPv4地址为`169.254.95.3`。

IPv6不配置地址，但IPv6强制有Link Local地址，需选择根据网卡地址生成LL地址的方式（EUI64）。

## MAC Address

usb gadget ecm/rndis设备在插入host时，由device端提供host的虚拟mac地址；对该地址做编码约定有利于客户端枚举到设备。

MAC地址编码约定如下：

1. 使用`98-E8-FB`作为前面3个字节，这些字节在以太网标准中是组织标识；
2. 第四和第五个字节用设备的短码填充；
3. 最后一个字节从USN的sha256值中取一个固定位置的值填充，增加随机性；
4. 最后一个字节首先计算出host_addr，該值加一获得dev_addr；

例如：

```
host_addr: 98:E8:FB:95:03:CD
dev_addr:  98:E8:FB:95:03:CE
```

这样编码之后在host一端，客户端可以直接根据mac地址推算出客户端的IPv4地址和IPv6地址（设备端使用EUI64生成IPv6的Link Local地址）。

> 注意：mac地址的第一位要求：
> 1. 最低位为`0`，否则为广播地址；
> 2. 次低位为`1`则是虚拟地址；在标准中是允许的，但如果用这样的地址作为host_addr，host一端，内核驱动会生成随机mac地址；即第一位应避免使用`x2/x6/xA/xE`

## 初始化

初始化时建立如下文件系统文件：

```
<volume root>
  data/
    init/
      sn 
      usn
      hostname    
      machine-id
      usb0.env 
``` 

其中`usb0.env`文件包含以下内容，以环境变量格式存储；

- serial number
- manufacturer
- product
- host_addr
- dev_addr

## 其他

Ubuntu的udev rules会根据如下规则命名网卡。

```
ATTR{address}=="?[014589cd]:*"
```