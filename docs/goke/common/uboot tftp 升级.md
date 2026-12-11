# uboot tftp 升级

## 1. 配置网络

```
setenv ipaddr 10.5.57.90
setenv gatewayip 10.5.57.254
setenv netmask 255.255.255.0
setenv serverip 10.5.57.21
saveenv
```

测试网络连通性

```
ping 10.5.57.21
```



## 2. 下载和烧写镜像

> [!NOTE]
>
> 先确保服务端的 tftp 服务器已经正常启动

### 先打开 flash

```
sf probe 0
```

### 烧 bootargs

```
tftpboot bootargs.bin
sf erase 0x80000 0x40000
sf write 0x40080000 0x80000 0x40000
```

### 烧 kernel

```
tftpboot kernel
sf erase 0x100000 0x500000
sf write 0x40080000 0x100000 0x500000
```

### 烧 rootfs

```
tftpboot rootfs.squashfs
sf erase 0x600000 0x700000
sf write 0x40080000 0x600000 0x700000
```

### 烧 data

```
tftpboot data.jffs2
sf erase 0xD00000 0x300000
sf write 0x40080000 0xD00000 0x300000
```





## 3. 写入镜像到 Flash

```
sf probe 0
sf erase 0x100000 0x400000
sf write 0x42000000 0x100000 0x400000
```

sf 工具 help：

```
sf - SPI flash sub-system

Usage:
sf probe [[bus:]cs] [hz] [mode] - init flash device on given SPI bus
                                  and chip select
sf read addr offset|partition len       - read `len' bytes starting at
                                          `offset' or from start of mtd
                                          `partition'to memory at `addr'
sf write addr offset|partition len      - write `len' bytes from memory
                                          at `addr' to flash at `offset'
                                          or to start of mtd `partition'
sf erase offset|partition [+]len        - erase `len' bytes from `offset'
                                          or from start of mtd `partition'
                                         `+len' round up `len' to block size
sf update addr offset|partition len     - erase and write `len' bytes from memory
                                          at `addr' to flash at `offset'
                                          or to start of mtd `partition'
sf protect lock/unlock sector len       - protect/unprotect 'len' bytes starting
                                          at address 'sector'
```

