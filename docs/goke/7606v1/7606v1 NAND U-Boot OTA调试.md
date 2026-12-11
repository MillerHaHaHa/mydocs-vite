# 7606V1 g850pro NAND U-Boot OTA 调试记录

## 1. 现象

板型：`xm7605v12_g850pro`，128MB SPI NAND（GD5F1GM7UEYIG，2K page / 128B OOB / 24bit ECC）。

使用 `xm_ota` 更新 U-Boot 后，串口停在：

```text
Boot auxcode success
Bootrom success

System startup
▒4ͫ4ͫ4ͫ4ͫ...
```

后续全是乱码，无法进入 U-Boot。

关键现象：

- 同一个 `uboot.bin` 用 Flash 烧写工具擦除、写入可以正常启动。
- `xm_ota` 下载 CRC、写入进度、Linux 侧回读校验都正常。
- 因此问题不是镜像内容或 TFTP 下载，而是 **NAND 写入布局与 BootROM 预期不一致**。

## 2. 根因

### 2.1 BootROM 需要的是 raw page+OOB，而不是硬件 ECC 数据页

最初 `xm_ota` 对 U-Boot 使用：

- `MTD_OPS_PLACE_OOB`
- Linux FMC100 硬件 ECC

Linux 自己可以通过硬件 ECC 读回并校验成功，但 BootROM 读取 U-Boot 时使用的布局不同，导致：

- BootROM 能读到包装层前半段，所以能打印 `System startup`；
- 后续压缩 U-Boot 数据/ECC 不匹配，解压或跳转后乱码。

厂商 FastBurn 流程实际使用的是 `nand_product` 生成的 raw page+OOB 镜像。

### 2.2 U-Boot 镜像必须带 save-pin

厂商 `nand_product` 的说明中明确：

> When make the uboot image, the Save Pin Mode select 1, others select 0.

本次 U-Boot 参数：

```text
page type : 0     -> 2KB
ecc type  : 3     -> 24bit/1K
oob size  : 128
yaffs     : 0
randomizer: 0
pages/block: 64
save pin  : 1
```

对应命令：

```sh
./nand_product uboot.bin uboot_raw.bin 0 3 128 0 0 64 1
```

`nand_product` 会做几件 `xm_ota` 原来没有做的事：

1. 按 FMC100 2K/24bit 布局重排 ECC；
2. 每页生成 `2048 + 128 = 2176` 字节；
3. OOB 的 `oob[30..31]` 写入 EPM 标记 `0x0000`；
4. 对 page0 的第 1 个 32B sector（偏移 32..63）做反转；
5. 对 page1 的第 0 个 32B sector（偏移 0..31）做反转；
6. 补齐到完整的 64 page/block。

本次 `uboot.bin`：

```text
原始大小: 319432 字节 (0x4dfc8)
raw 大小 : 417792 字节 (0x66000)
页数    : 192 页 = 3 个 block
```

## 3. 最终实现

### 3.1 xm_ota 生成厂商兼容的 raw U-Boot

代码位置：

```text
src/ota_nand.c
src/nand_product/
```

处理逻辑：

- 识别 NAND 的 `fastboot` / `boot` 分区；
- 把 `uboot.bin` 转成 raw page+OOB；
- 通过 `MEMWRITE(MTD_OPS_RAW)` 写入；
- 使用 `MTDFILEMODE RAW` 回读并逐字节校验。

`src/nand_product/` 直接复用 SDK 中 FMC100 ECC/OOB 代码，保证和厂商工具一致。

生成结果与厂商工具对比：

```sh
./nand_product uboot.bin /tmp/uboot_nand.raw 0 3 128 0 0 64 1
cmp /tmp/uboot_nand.raw /tmp/uboot_xm_ota.raw
```

本次结果 `cmp` 完全一致。

### 3.2 内核 FMC100 驱动支持真正的 MTD_OPS_RAW

仅有 raw 镜像还不够。原 FMC100 驱动即使收到 `MTD_OPS_RAW`，DMA 传输时仍然会开启硬件 ECC 和 randomizer，导致 raw 镜像再次被改写。

修改：

```text
lotus/drivers/mtd/fmc100/fmc100_host.h
lotus/drivers/mtd/fmc100/fmc100_xnand.c
```

核心点：

- `lotus_fmc100_xnand_mtd_read_oob()` / `write_oob()` 中记录 `xnand->raw_mode`；
- `lotus_fmc100_xnand_dma_transfer()` 在 raw 模式下：
  - 关闭控制器 ECC；
  - 关闭 randomizer；
  - 设置 `DMA_LEN = oobsize`；
  - 操作结束后恢复标志。

这样 `MEMWRITE(MTD_OPS_RAW)` 才会按镜像内容原样写入 page+OOB。

### 3.3 xm_ota 的工作目录校验

调试中遇到：

```text
ERROR: open /var/tmp/xm_ota/nand_partitions.xml.part failed: Not a directory
```

原因是 `/var/tmp/xm_ota` 已存在且是普通文件，原 `ota_mkdir_p()` 把 `mkdir()` 的 `EEXIST` 直接当成“目录已存在”。

修复：

- `mkdir()` 返回 `EEXIST` 时再 `stat()`，必须确认是目录；
- 默认工作目录不可用时回退到 `/tmp/xm_ota`。

## 4. 调试中发现的额外坑

### 4.1 regop 解析器 bug

`/proc/flash/regop/spinand` 接口本身也有两个问题：

1. `regop_intf.c` 对 `vmalloc()` 出来的内核缓冲区调用 `access_ok()`，在 ARM 上返回 false，导致所有 `cmd=...` 都报：

   ```text
   mtd-regop: Invalid key word: "cmd"
   ```

2. `memparse()` 解析完 `0x9f` 后，新的解析位置没有回传给外层循环，导致继续从 `x9f` 开始解析：

   ```text
   mtd-regop: Invalid key word: "x"
   ```

内核中已修复这两处，但最终方案不再依赖 regop 页编程。

另外，`/proc/flash/regop/spinand` 的寄存器操作路径适合读 ID 等小命令，**不适合 SPI NAND 的 DMA 页编程**。调试时出现过：

- 读 ID 正常；
- 写 page0 后回读整页仍是 `FF`；
- 说明 PLD/PE 实际没有写进 NAND。

### 4.2 Linux 回读通过不代表 BootROM 能启动

硬件 ECC 写入 + Linux 回读校验通过，只能证明 Linux 驱动能读回，不代表 BootROM 使用了同样的 ECC/OOB/save-pin 布局。

判断 U-Boot 更新是否可靠，应至少满足：

1. raw 镜像与厂商 `nand_product` 输出一致；
2. raw 写入后通过 `MTDFILEMODE RAW` 回读逐字节一致；
3. 上电后 BootROM 能进入 U-Boot。

## 5. 正常更新流程

### 5.1 构建

U-Boot：

```sh
source build/env.sh
make SDK_CFGFILE=configs/xm7605v12/xm7605v12_g850pro_linux-5.10_cfg.mk uboot
```

内核（必须包含 FMC100 raw_mode 修改）：

```sh
make SDK_CFGFILE=configs/xm7605v12/xm7605v12_g850pro_linux-5.10_cfg.mk linux
```

Buildroot 包：

```sh
make -C source/buildroot/buildroot-2026.08 \
  O=source/buildroot/buildroot-2026.08/output/xm7606/xm7605v12_g850pro \
  xm-ota-rebuild
```

### 5.2 更新 U-Boot

先不自动重启：

```sh
xm_ota --server 192.168.1.20 --part fastboot --no-reboot
```

正常日志：

```text
[ota] image ... uses generated raw data+OOB (save-pin)
[ota] write 10%
...
[ota] write 100%
[ota] verify crc=... (raw data+oob)
[ota] selected partitions written and verified
```

确认校验通过后再重启：

```sh
reboot
```

启动应正常通过：

```text
System startup
Uncompress ...
U-Boot 2020.01 ...
```

## 6. 恢复方法

如果 U-Boot 更新失败或中途断电，板子可能无法启动。此时不要反复重启，直接用 Flash 烧写工具恢复：

1. 烧写 `uboot.bin`；
2. 必要时同时烧写 `kernel`；
3. 确认板子启动后，再重新执行 `xm_ota` 更新。

## 7. 结论

本次问题的本质不是 `xm_ota` 下载或校验错误，而是 **U-Boot 在 NAND 上的存储格式与 BootROM 要求不一致**。

最终方案：

- U-Boot 使用厂商 `nand_product` 兼容的 raw page+OOB + save-pin 格式；
- 写入时必须使用真正的 `MTD_OPS_RAW`，内核驱动关闭 ECC/randomizer；
- 写入后 raw 回读校验；
- kernel 必须包含 FMC100 raw_mode 修改。

后续 7606V1 NAND 板型更新 U-Boot 时，不要再用“数据页 + 硬件 ECC”的方式直接写 `uboot.bin`。
