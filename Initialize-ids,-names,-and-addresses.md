During first boot the following things are initialized:

```
<volume root>
  /info
    usn - contains user sn
    hostname - "pan${usn:0:4}", eg: pan8726
    machine id - usn hash truncated to 32 characters
    usb0.env, including:
      serial - usn
      manufacturer - Shanghai Dingnan Co., Ltd
      product - Smart Drive
      host_addr - 82:xx:xx:xx:xx:xx xs are truncated hash of usn
      dev_addr - 8E:xx:xx:xx:xx:xx
``` 