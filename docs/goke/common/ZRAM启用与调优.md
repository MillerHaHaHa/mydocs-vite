# ZRAM 交换内存启用与调优总结

> 适用平台：XM7605V12（xmfalcon）/ Linux 5.10.130 / BusyBox rootfs
> 涉及内存档位：124M（MemTotal ≈ 117M）与 ~56M（另一台设备实测）

---

## 1. 背景与目标

内核侧已开启 ZRAM 支持，需要在 rootfs 启动脚本中**自动把 zram 配置成 swap**，
用于在低内存（124M/56M）场景下缓解内存压力、避免 OOM kill。

Linux 5.10 的 zram 是**块设备 + 作为 swap 使用**的模型：
设置容量 → `mkswap` → `swapon` 三步。

---

## 2. 内核必要配置

### 2.1 Kconfig 依赖关系

`source/kernel/linux-5.10.y/drivers/block/zram/Kconfig`：

```
config ZRAM
	tristate "Compressed RAM block device support"
	depends on BLOCK && SYSFS && ZSMALLOC && CRYPTO
	select CRYPTO_LZO
```

要点：

- 打开 `CONFIG_ZRAM` 后，`ZSMALLOC`、`CRYPTO_LZO`、`CRYPTO_ACOMP2`、`LZO_COMPRESS/DECOMPRESS`
  会被**自动 select**，不需要手工逐个去开；
- 但 `CONFIG_SWAP` 以及 `BLOCK` / `SYSFS` / `CRYPTO` 这些依赖项**不会被自动打开**；
- **最常见的坑：只开了 ZRAM，忘了 `CONFIG_SWAP`** → 设备能建、`mkswap` 能跑，但 `swapon` 直接失败。

### 2.2 必须打开的配置清单

| 配置项 | 本平台值 | 作用 | 来源 |
| --- | --- | --- | --- |
| `CONFIG_SWAP` | `=y` | 启用 swap 子系统，`mkswap/swapon` 的前提 | **必须手动开** |
| `CONFIG_ZRAM` | `=y` | zram 压缩块设备（本平台编进内核，非 .ko） | 主开关 |
| `CONFIG_ZSMALLOC` | `=y` | 压缩页内存分配器 | 被 ZRAM `select` |
| `CONFIG_CRYPTO` | `=y` | 压缩算法框架 | 依赖项，一般默认 y |
| `CONFIG_CRYPTO_LZO` | `=y` | 默认压缩算法 `lzo-rle` 的载体 | 被 ZRAM `select` |
| `CONFIG_CRYPTO_ACOMP2` | `=y` | 异步压缩 API（acomp） | 被 CRYPTO_LZO `select` |
| `CONFIG_LZO_COMPRESS` | `=y` | lzo 压缩库 | 被 CRYPTO_LZO `select` |
| `CONFIG_LZO_DECOMPRESS` | `=y` | lzo 解压库 | 被 CRYPTO_LZO `select` |
| `CONFIG_BLOCK` | `=y` | 块设备子系统 | 依赖项，一般默认 y |
| `CONFIG_SYSFS` | `=y` | 提供 `/sys/block/zram0/*` 配置接口 | 依赖项，**脚本靠它配置** |

> **关于默认压缩算法**：5.10 里 zram 的默认算法是 `lzo-rle`
> （`zram_drv.c: static const char *default_compressor = "lzo-rle";`），
> 它由 `CONFIG_CRYPTO_LZO` 一并编出
> （`crypto/Makefile: obj-$(CONFIG_CRYPTO_LZO) += lzo.o lzo-rle.o`）。
> **本版本没有单独的 `CONFIG_CRYPTO_LZO_RLE` 选项**，不必去找。

### 2.3 可选配置（按需开启）

| 配置项 | 本平台 | 说明 |
| --- | --- | --- |
| `CONFIG_ZRAM_WRITEBACK` | not set | 把不可压缩/空闲页回写到后端块设备。本平台没有后端设备，**不需要** |
| `CONFIG_ZRAM_MEMORY_TRACKING` | not set | 通过 debugfs 跟踪块状态，依赖 `DEBUG_FS`，**仅调试用** |
| `CONFIG_ZSMALLOC_STAT` | not set | zsmalloc 统计信息，**仅调试用** |
| `CONFIG_CRYPTO_ZSTD` | - | 换用 zstd：压缩率更高，CPU 开销更大 |
| `CONFIG_CRYPTO_LZ4` / `CONFIG_CRYPTO_LZ4HC` | - | 换用 lz4：速度更快，压缩率略低 |
| `CONFIG_CRYPTO_DEFLATE` | - | 换用 deflate |
| `CONFIG_CRYPTO_842` | - | 换用 842 |

> 换算法后需在**设置 disksize 之前**切换：
> `echo zstd > /sys/block/zram0/comp_algorithm`

### 2.4 menuconfig 路径

| 配置 | 路径 |
| --- | --- |
| `CONFIG_SWAP` | General setup → Support for paging of anonymous memory (swap) |
| `CONFIG_ZRAM` | Device Drivers → Block devices → Compressed RAM block device support |
| `CONFIG_ZSMALLOC` | Memory Management options → Memory allocator for compressed pages（被 ZRAM 选中） |
| `CONFIG_CRYPTO_LZO` | Cryptographic API → Compression → LZO compression algorithm（被 ZRAM 选中） |

### 2.5 本平台的落地位置（defconfig）

内核配置来自 `xmfalcon_defconfig`（`cfg.mk` 中 `CONFIG_XMEDIA_KERNEL_DEFCONFIG=xmfalcon_defconfig`）。
**要改配置必须改 defconfig，只改 `out/` 下的 `.config` 重新编译会丢。**

文件：`source/kernel/linux-5.10.y/arch/arm/configs/xmfalcon_defconfig`

```
116:CONFIG_SWAP=y
709:CONFIG_BLOCK=y
799:CONFIG_ZSMALLOC=y
800:# CONFIG_ZSMALLOC_STAT is not set
1180:CONFIG_ZRAM=y
1181:# CONFIG_ZRAM_WRITEBACK is not set
1182:# CONFIG_ZRAM_MEMORY_TRACKING is not set
2700:CONFIG_SYSFS=y
2868:CONFIG_CRYPTO=y
2990:CONFIG_CRYPTO_LZO=y
```

校验**编译产物**里的配置是否真正生效：

```sh
grep -nE "^CONFIG_(SWAP|ZRAM|ZSMALLOC|CRYPTO|CRYPTO_LZO|CRYPTO_ACOMP2|LZO_COMPRESS|LZO_DECOMPRESS)=" \
    out/xm7605v12/linux-5.10.y/.config
```

期望输出：

```
116:CONFIG_SWAP=y
799:CONFIG_ZSMALLOC=y
1180:CONFIG_ZRAM=y
2868:CONFIG_CRYPTO=y
2885:CONFIG_CRYPTO_ACOMP2=y
2990:CONFIG_CRYPTO_LZO=y
3074:CONFIG_LZO_COMPRESS=y
3075:CONFIG_LZO_DECOMPRESS=y
```

---

## 3. rootfs 启动脚本机制

`/etc/init.d/rcS` 会按文件名顺序执行所有可执行脚本：

```sh
for initscript in /etc/init.d/S[0-9][0-9]*
do
	[ -x $initscript ] && $initscript
done
```

现有脚本与职责：

| 脚本 | 作用 |
| --- | --- |
| `S00devs` | 加载 `/lib/modules` 下的 .ko，mknod 基础设备节点 |
| `S01udev` | 无 udevd 时走 mdev：`mdev -s` 为所有已存在设备创建 /dev 节点 |
| `S80network` | 网络配置 |
| `S90user` | 挂载 `/user`(jffs2) 并执行 `/user/config.sh` |

> `/dev` 在 fstab 里是 **tmpfs**，`/dev/zram0` 节点是由 `S01udev` 里的
> `mdev -s` 根据 sysfs 扫描生成的。

`S90user → /user/config.sh` 里会启动主程序 `multi_cam.upx`，所以：

**zram 脚本必须排在 S01udev 之后、S90user 之前 → 选用编号 `S10zram`。**

---

## 4. S10zram 脚本内容

路径：`out/xm7605v12/rootfs/etc/init.d/S10zram`（需 `chmod +x`，rcS 只跑可执行文件）

```sh
#!/bin/sh
#
# S10zram - enable zram swap at boot
#
# 前提: kernel CONFIG_SWAP=y, CONFIG_ZRAM=y (zram 已编进内核)
# Linux OS 内存约 124MB, disksize 取 64MB(约一半)作为交换区容量,
# 实际占用 DDR 的是压缩后的页面, 通常远小于 64MB。
# BusyBox 已提供 mkswap/swapon/swapoff。

ZRAM_DEV=/dev/zram0
ZRAM_SIZE=$((32 * 1024 * 1024))          # 32 MiB, 可按需改成 64M/96M/124M

# 若 zram 编成模块则先加载(编入内核时此行为 no-op)
modprobe zram 2>/dev/null || true

# /dev 是 tmpfs, 确保设备节点存在(一般 S01udev 的 mdev -s 已创建)
if [ ! -b "$ZRAM_DEV" ] && [ -r /sys/block/zram0/dev ]; then
	majmin=$(cat /sys/block/zram0/dev)   # 形如 254:0, 主设备号由内核动态分配
	mknod "$ZRAM_DEV" b "${majmin%:*}" "${majmin#*:}" 2>/dev/null || true
fi

# zram 不可用时直接退出, 不影响后续启动
[ -b "$ZRAM_DEV" ] || exit 0

# 已启用过 swap(例如脚本被重复执行)则跳过
grep -q "$ZRAM_DEV" /proc/swaps && exit 0

# 默认 disksize=0, 必须先写容量再 mkswap/swapon
echo "$ZRAM_SIZE" > /sys/block/zram0/disksize || exit 1
mkswap "$ZRAM_DEV" || exit 1
swapon "$ZRAM_DEV" || exit 1

echo "[zram] swap enabled: $((ZRAM_SIZE / 1024 / 1024)) MiB on $ZRAM_DEV"

# 可选调优: swappiness 范围 0-200, 默认 60; 想让内核更积极压缩换页可调大
# sysctl -w vm.swappiness=100
```

### 脚本要点

1. **必须先写 `disksize`**：zram 设备默认容量是 0，不写容量直接 `mkswap` 会失败。
2. **不要写死主设备号**：用 `/sys/block/zram0/dev` 动态读取，兜底 `mknod`。
3. **判重**：`grep -q "$ZRAM_DEV" /proc/swaps`，重复执行不会破坏已在用的 swap。
4. **失败不阻塞启动**：zram 不可用时 `exit 0`，不影响其它初始化。
5. **编号决定时序**：`S10zram` 恰好晚于 `S01udev`（节点就绪）、早于 `S90user`（业务启动）。

---

## 5. 构建集成（保证改动不丢）

`out/` 是打包 staging 目录，若被重新生成会丢改动，因此做两处固化：

**（1）脚本源码放到 `user/scripts/S10zram`**

**（2）`make-rootfs.sh` 中增加拷贝**（与 S90user 放在一起）：

```sh
# copy init scripts
cp user/scripts/S90user $ROOTFS_BASE_PATH/etc/init.d/
cp user/scripts/S10zram $ROOTFS_BASE_PATH/etc/init.d/
chmod +x $ROOTFS_BASE_PATH/etc/init.d/S10zram
```

之后每次 `./make-rootfs.sh` 都会自动把脚本装进 rootfs 并打进 `rootfs.squashfs`。

---

## 6. 启动验证

```sh
# 1) 是否挂上 swap
cat /proc/swaps
# /dev/zram0  partition  65532  6400  -2

# 2) 系统内存/Swap 概览
free

# 3) zram 真实占用与压缩率
cat /sys/block/zram0/mm_stat
```

---

## 7. ZRAM_SIZE 容量评估方法

### 7.1 disksize 是什么

`disksize` 是**未压缩的交换容量上限**，**不是**实际占用的 DDR。

```
实际 DDR 占用 ≈ 压缩后大小 = compr_data_size
最坏情况        = disksize（数据完全不可压缩时）
一般情况        ≈ disksize / 压缩率
```

### 7.2 关键观测指标

| 来源 | 字段 | 含义 |
| --- | --- | --- |
| `/proc/swaps` | `Used` | 已换出的**未压缩**数据量 |
| `/proc/swaps` | `SwapFree` | 剩余交换容量，**掉到 0 = 容量不够** |
| `/proc/meminfo` | `MemAvailable` | 真实可用余量，**主要健康指标** |
| `/proc/meminfo` | `AnonPages` | 可被换出的匿名页总量 |
| `mm_stat` | `orig_data_size` | 当前交换区内未压缩数据量 |
| `mm_stat` | `compr_data_size` | 当前压缩后大小（≈真实 DDR 占用） |
| `mm_stat` | `mem_used_max` | zram 真实占用的历史峰值 |

### 7.3 mm_stat 字段（Linux 5.10）

```
orig_data_size  compr_data_size  mem_used_total  mem_limit
mem_used_max    same_pages       pages_compacted huge_pages
```

- `orig_data_size` / `compr_data_size` = 当前存储的未压缩 / 压缩后字节数
- `mem_used_total` = 当前 zram 实际占用的内存（≈ compr_data_size + 元数据）
- `mem_used_max` = 上述值的历史最高水位
- `same_pages` = 检测到的全同页数量（压缩率异常高的常见原因）
- `huge_pages` = 压缩效果差、按原样存储的页数

### 7.4 判断流程

```sh
# 压测中定期采样
watch -n 5 'cat /proc/swaps; grep -E "MemAvailable|AnonPages" /proc/meminfo; cat /sys/block/zram0/mm_stat'
```

**判据：**

| 现象 | 结论 | 动作 |
| --- | --- | --- |
| `SwapFree` 接近 0，且 `orig_data_size` 持续增长 | 容量不足 | 调大 `ZRAM_SIZE` |
| `mem_used_max` 接近 `disksize` 并仍在涨 | 真实占用失控 | 评估扩容或降 swappiness |
| `SwapFree` 剩很多，`mem_used_max << disksize` | 容量富余 | 可适当调小以降低最坏风险 |
| `MemAvailable` 长期 < 10% 且无 OOM | 内存慢性紧张 | 查业务占用 / 调 swappiness，而非堆容量 |

**估算公式：**

```
真实 DDR 最坏占用 ≈ disksize / 实测压缩率
```

> 压缩率**不是常数**：空闲/零页多的场景可达 5~8:1，
> 被迫换出业务堆页时可能只有 1.5~3:1。**做容量决策要用保守值**。

---

## 8. 实测数据与结论

### 8.1 设备 A —— 124M 档（MemTotal ≈ 117M，64M zram）

```
multi_cam: VmRSS 30M / VmSwap 468k
MemAvailable: 52~59 MB        <- 余量充足
SwapTotal/Free: 65532 / 62204 kB  <- 仅用 7%
mm_stat: orig 6.36M / compr 3.86M / mem_used_max 4.3M
压缩率 ≈ 1.65:1
```

**结论**：系统无内存压力（MemAvailable 50M+），zram 仅用了 ~6M 未压缩 / ~4M 压缩，
64M 容量**严重富余且无必要**。

> `VmData: 459MB` 是**虚拟地址空间（commit 记账）**，不代表物理占用，不要被它误导。

**建议**：降到 32M。按 1.65:1 估算，64M 最坏吃 ~40M DDR，32M 只吃 ~19M，更安全。

### 8.2 设备 B —— 56M 档（MemTotal ≈ 56M，32M zram）

```
MemAvailable: 9.5~11.4 MB     <- 真的紧张（仅剩 ~17~20%）
AnonPages: 28.2 MB            <- 占 RAM 49%
SwapTotal/Used: 32764 / 2304 kB  <- 仅用 7%，swap 几乎没被用起来
mm_stat: orig 2.29M / compr 0.29M / mem_used_max 1.65M
压缩率 ≈ 7.8:1
```

**结论**：

1. zram 真实占用仅 ~0.8M，`32M` 从最坏情况看也很安全（按 7.8:1 最坏 ~4M），
   **但这是当前这批页的乐观压缩率**；按保守 2:1 估，最坏要吃 ~16M（占 56M 的 28%），
   **不要盲目加大容量**。
2. 病根**不是 swap 容量不够**，而是 `MemAvailable` 只剩 10M 的慢性内存紧张。
3. 需核对 `osmem` 配置：`MemTotal` 只有 56M，但 `user/scripts/config.sh` 中
   `OSMEM="124M"`，若 uboot 实际分配与该值不一致，会导致模块内存布局错位。

### 8.3 两台设备对比

| 项目 | 设备 A（124M 档） | 设备 B（56M 档） |
| --- | --- | --- |
| MemTotal | 117M | 56M |
| MemAvailable | 52~59M | 9.5~11M |
| zram 容量 | 64M | 32M |
| zram 实际用量（未压缩/压缩） | 6.4M / 4M | 2.2M / 0.8M |
| 压缩率 | 1.65:1 | 7.8:1 |
| 系统状态 | 余量充足，zram 富余 | 内存紧张，但 swap 未用满 |
| 建议 | 降到 32M | 保持 32M，排查内存占用与 osmem |

---

## 9. 调优建议

1. **容量**：以压测峰值为准，`SwapFree` 见底才扩容；`SwapFree` 长期富余就缩小。
2. **swappiness**（`/proc/sys/vm/swappiness`，范围 0-200，默认 60）：
   - zram 无磁盘 I/O 开销，可适当调高（如 100）让内核更积极换出匿名页；
   - 但压缩需 CPU，低算力场景不宜过高。
3. **压缩算法**：默认 `lzo-rle`；查看/切换：
   ```sh
   cat /sys/block/zram0/comp_algorithm
   echo zstd > /sys/block/zram0/comp_algorithm   # 需内核已开 CONFIG_CRYPTO_ZSTD，且要在设 disksize 前
   ```
4. **优先解决真正的内存大头**：`Cached` 是可回收的，`AnonPages` 才是 zram 能救的；
   若 `SUnreclaim`/Slab 偏大，先查 `/proc/slabinfo` 和进程 RSS。
5. **容量上限经验值**：低内存嵌入式设备一般取 OS 内存的 **1/4 ~ 1/2**，
   并在最坏情况下（不可压缩）不危及系统余量。

---

## 10. 常见问题排查

| 现象 | 原因 | 处理 |
| --- | --- | --- |
| `/dev/zram0` 不存在 | mdev 未创建节点 | 确认 `S01udev` 已执行 `mdev -s`；脚本内已做 `mknod` 兜底 |
| `/sys/block/zram0` 不存在 | 内核未开 `CONFIG_ZRAM`，或 `ZSMALLOC`/`SYSFS` 依赖不满足 | 检查 2.2 清单，确认 `.config` 已生效并重编内核 |
| 写 `disksize` 失败 | 设备已被占用 / 路径不对 | 先 `swapoff /dev/zram0`，检查 `/sys/block/zram0` 是否存在 |
| `mkswap` 报失败 | 容量为 0 | 必须先写 `disksize` |
| `swapon` 失败/提示不支持 | 内核没开 `CONFIG_SWAP` | 打开 `CONFIG_SWAP` 并重编内核（最易漏的一项） |
| `swapon` 报 "Invalid argument" 且算法相关 | 内核未包含该压缩算法 | 确认 `CONFIG_CRYPTO_LZO`（默认）或对应算法已开 |
| swap 一直不用 | swappiness 偏低 / 无压力 | 提高 swappiness；用压测制造真实压力 |
| OOM 仍发生 | swap 不够或不可换页内存过多 | 查 `dmesg \| grep -i oom`、`AnonPages`、CMA/ION 占用 |
| 改了 `out/` 后重建丢失 | staging 目录被覆盖 | 固化到 `user/scripts/` + `make-rootfs.sh`（见第 5 节） |
| 改了 `.config` 后重建丢失 | 只改产物未改 defconfig | 改 `arch/arm/configs/xmfalcon_defconfig`（见 2.5） |

---

## 11. 参数速查

| 项 | 路径/命令 |
| --- | --- |
| 内核配置校验 | `grep -nE "^CONFIG_(SWAP\|ZRAM\|ZSMALLOC\|CRYPTO_LZO)=" out/xm7605v12/linux-5.10.y/.config` |
| 内核配置入口 | `source/kernel/linux-5.10.y/arch/arm/configs/xmfalcon_defconfig` |
| 交换总览 | `cat /proc/swaps` |
| 内存概览 | `cat /proc/meminfo`、`free` |
| 设置容量 | `echo $((64*1024*1024)) > /sys/block/zram0/disksize` |
| 设备号 | `cat /sys/block/zram0/dev` |
| 压缩统计 | `cat /sys/block/zram0/mm_stat` |
| 压缩算法 | `cat /sys/block/zram0/comp_algorithm` |
| 重置设备 | `echo 1 > /sys/block/zram0/reset`（需先 swapoff） |
| swappiness | `sysctl -w vm.swappiness=100` |

---

_整理时间：2026-09-23_
