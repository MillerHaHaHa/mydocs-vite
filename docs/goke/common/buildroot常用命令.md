

# F303

全部重新编译

```
make O=output/xm7606/xm7605v12_f303 clean
```

修改配置文件后，需要先刷新配置 .config，然后重新生成

```
make O=output/xm7606/xm7606v13_rbb xm7606_xmfalcon_defconfig
```

修改 .config 后保存

```
make O=output/xm7606/xm7606v13_rbb savedefconfig \
  BR2_DEFCONFIG="$PWD/configs/xm7606_xmfalcon_rbb_defconfig"
```



重新编译 xcam

```
make SDK_DIR=/home/huangmingle/projects/goke/buildroot/xm7206_sdk XCAM_SDK_OUT=/home/huangmingle/projects/goke/buildroot/xm7206_sdk/out/xm7206v11a_c6c SDK_CFGFILE=configs/xm7206v11a/xm7206v11a_c6c_linux-5.10_cfg.mk XCAM_CFGFILE=configs/xcam_xmorca_c6c_cfg.mk build -j
```

重新打包 xcam

```
make O=output/xm7606/xm7605v12_f303 xm7606-multi-cam-rebuild
```

```
make O=output/xm7206/xm7206v11a_c400 xm7206-multi-cam-rebuild
```

重新打包 sample_vio

```
make O=output/xm7206/xm7206v11a_ms7024 xm7206-sample-vio-reinstall
```



重新打包 aic8800

```
make O=output/xm7606/xm7605v12_f303 aic8800-reinstall
```

重新打包 ittb-control

```
make O=output/xm7606/xm7606v13_rbb xm7606-ittb-control-reinstall
```

重新生成 f303 镜像

```
JOBS=$(nproc) ./board/goke/xm7606/build.sh xm7605v12 f303
```

重新生成 C400 镜像

```
JOBS=$(nproc) ./board/goke/xm7206/build.sh xm7206v11a c400
```

手动挂载 nfs

```
mount -t nfs -o vers=3,nolock,proto=tcp 192.168.143.186:/home/huangmingle /nfsroot
```

```
cat > /data/nfsroot <<'EOF'
SERVER="192.168.143.186:/home/huangmingle"
EOF
/etc/init.d/S81nfsroot restart
```

临时替换ko

```
export XM7205_SDK_DIR="$PWD/../xm7205v1_sdk"
export XM7205_SDK_OUT="$XM7205_SDK_DIR/out/xm7205v13_yg03s"
export XM7205_SDK_CFG=configs/xm7205v13/xm7205v13yg03s_linux-6.6_cfg.mk

cp /home/huangmingle/projects/goke/buildroot/xm7205v1_sdk/xm_vo.ko \
   /home/huangmingle/projects/goke/buildroot/xm7205v1_sdk/out/xm7205v13_yg03s/ko/xm_vo.ko

cd /home/huangmingle/projects/goke/buildroot/buildroot
make O=output/xm7205/xm7205v13_yg03s target-post-image
```



设置静态 IP

```
iface eth0 inet static
	address 10.5.57.47
	netmask 255.255.255.0
	gateway 10.5.57.1
	post-up echo 'nameserver 192.168.143.188' > /etc/resolv.conf
```

ota

```
xm_ota --server 10.5.57.21 --part rootfs --part data
```

```
xm_ota --server 192.168.1.20 --part rootfs --part data
```

