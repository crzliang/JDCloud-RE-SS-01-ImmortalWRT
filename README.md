# OWRT-ipq60xx-jdcloud_re-ss-01

面向 **JDCloud RE-SS-01（Qualcomm IPQ6000 / IPQ6018）** 的 ImmortalWrt 自编译固件仓库。当前已适配并编译 **Linux 6.18.67**，采用上游 QCA **PPE/EDMA 有线硬件加速 + NSS Wi-Fi offload** 架构，并保留 PassWall2、NetBird、MaoFan 主题/仪表盘和简体中文界面。

> 当前 6.18.67 已基于合并上游 `owrt` 后的 `main` 完成完整编译、固件打包并已实机刷入；首次使用或后续升级前建议确认启动、有线/无线、PPE/NSS offload 等基础功能。

## 分支说明（原始说明）

- `main` 为高通专用，无法编译其他平台。
- `owrt` 为多平台通用，可编译高通平台。
- 原始项目：<https://github.com/VIKINGYFY/immortalwrt>
- 高通部分源码参考：
  - <https://github.com/LiBwrt/openwrt-6.x>
  - <https://github.com/qosmio/openwrt-ipq>
  - <https://github.com/King-Of-Knights/openwrt-6.x>

## 上游仓库与版本

### 本仓库与基础项目

| 项目 | 地址/来源 | 说明 |
|---|---|---|
| 当前定制仓库 | <https://github.com/crzliang/JDCloud-RE-SS-01-ImmortalWRT> | 本仓库 origin |
| 原始 ImmortalWrt 分支 | <https://github.com/VIKINGYFY/immortalwrt> | 基于其默认分支 `owrt`（`main` 为高通专用旧 NSS 分支） |
| 6.18 内核与高通目标栈 | <https://github.com/VIKINGYFY/immortalwrt> `owrt`（`5acc510`） | `target/linux/generic`、`target/linux/qualcommax`、PPE/EDMA 驱动、6.18 DTS、6.18 补丁集 |
| 内核源码 | <https://www.kernel.org/> | **Linux 6.18.67**，SHA256 `5101aecb9198c8153f6915b5f5186333b8e5f01b7f19ae465f39c14dc3a0a54c` |
| 参考上游 | <https://github.com/openwrt/openwrt>、<https://github.com/immortalwrt/immortalwrt> | OpenWrt/ImmortalWrt 上游代码与 6.18 适配参考 |
| 上游合并状态 | 本地 `upstream` remote | 已合并 `upstream/owrt` `5acc510`（merge commit `d04c1e6a76`）；后续 `git fetch upstream owrt && git merge upstream/owrt` 即可同步 |

### 软件源（feeds）及固定提交

当前 [feeds.conf.default](feeds.conf.default) 已移除旧的 `nss_packages`、`sqm_scripts_nss` feed（6.18 改用上游 `package/qca-nss` 和内核内 PPE/EDMA 驱动）。本次构建实际提交记录在 `feeds.buildinfo`：

| Feed | 仓库 | 固定提交 |
|---|---|---|
| packages | <https://github.com/immortalwrt/packages.git> | `1b1c520da8b5249c6c902e42bf6685c21c5e4d55` |
| luci | <https://github.com/immortalwrt/luci.git> | `5ee584a3bab1e8766c1adc9e0aae260ee766584d` |
| routing | <https://github.com/openwrt/routing.git> | `ea8633da9c461a9bdc62a0323439d31180762e03` |
| telephony | <https://github.com/openwrt/telephony.git> | `06feffc2c154993f555b43756ef7db6dd7e58225` |
| video | <https://github.com/openwrt/video.git> | `55ed35b106afe87ce287fc5362509460d395a80f` |

注：合并上游 `owrt` 时保留了本仓库的 5-feed 配置，未采用上游的 `VIKINGYFY/routing`、`telephony` 分叉及 PON feed。

### 第三方与新增核心包来源

| 仓库 | 地址 | 固定提交 / 版本 | 集成位置 |
|---|---|---|---|
| PassWall2 | <https://github.com/Openwrt-Passwall/openwrt-passwall2> | `432261c`（`luci-app-passwall2` 26.12.1-r1） | `package/luci-app-passwall2/` |
| NetBird LuCI | <https://github.com/looong-cat/luci-app-netbird> | `5006f38`（v0.2.2） | `package/luci-app-netbird/` |
| MaoFan 主题/仪表盘 | <https://github.com/huladabang/luci-theme-maofan> | `b462e42`（v1.3.2） | `package/maofan/` |
| NSS 固件/Wi-Fi 驱动 | <https://github.com/VIKINGYFY/immortalwrt> `package/qca-nss` | 随上游 `owrt` | `package/qca-nss/{nss-firmware,nss-wifi-drv}/` |
| PPE 硬件 QoS | <https://github.com/VIKINGYFY/immortalwrt> `package/network/config/qca-ppe-qos`、`package/emortal/luci-app-qca-ppe-qos` | 20261220 / 20261122 | 已复制进 `package/` |

第三方包已复制进源码树，不依赖公共 SourceForge/官方 snapshot 软件源；公共源与本自编译固件的内核/ABI 不匹配，不能混用或 `apk upgrade`。

## 当前固件信息

| 项目 | 值 |
|---|---|
| Target / Subtarget | `qualcommax` / `ipq60xx` |
| Device | `jdcloud_re-ss-01`（JDCloud RE-SS-01） |
| 内核 | Linux **6.18.67** |
| 内核 vermagic | `9e0910042c035e4a796baae729e9b498` |
| 固件构建 revision | `r45385-f5ea08d3cb`（以 `version.buildinfo` / `profiles.json` 为准） |
| 预装软件包总数 | **320**（63 个功能增强包 + 257 个系统/6.18 基础包） |
| 镜像文件名 | 自动带内核版本，如 `immortalwrt-k6.18.67-qualcommax-ipq60xx-jdcloud_re-ss-01-squashfs-sysupgrade.bin` |
| rootfs 内核模块 | 仅 `/lib/modules/6.18.67`（171 个 `.ko`） |

镜像命名由 `include/image.mk` 的 `IMG_PREFIX` 自动拼接 `k$(LINUX_VERSION)`；镜像内 `manifest` 的 `kernel` 条目与 `profiles.json` 的 `version`/`vermagic` 也记录同一内核版本。

## Linux 6.18 架构调整（相对 6.12 构建）

6.12 使用的旧 `qca-nss-drv`/`qca-nss-ecm`/`qca-ssdk` + `nss_packages` feed 数据面在 6.18 不再使用，改为上游 `VIKINGYFY/immortalwrt` 6.18 的官方方案：

- **有线数据面**：内核内置原生 `qca_ppe.ko`（`CONFIG_QCOM_80211AX_PPE=y`）+ `qca_edma.ko`（`CONFIG_QCOM_EDMA=y`），由 `qca8k` DSA 交换机驱动和 `qca-ppe-qos` 管理硬件 QoS。
- **Wi-Fi offload**：`kmod-nss-wifi-drv` + `nss-firmware-ipq60xx`（12.5 固件）+ `ath11k-firmware-ipq6018-ddwrt`，配合 mac80211/ath11k NSS 补丁；服务为 `/etc/init.d/nss-wifi`（默认 `offload=1`）。
- **mac80211**：升级到 backports **7.2**（`kmod-mac80211 6.18.67.7.2-r84`）并启用 `ATH11K_NSS_WIFI`。

相对 6.12.123 构建，合并上游 `owrt` 后的 6.18 manifest（320 包）净变化为**新增 29 个、移除 33 个**。其中 6.18 架构/硬件加速直接新增 16 个：

```text
ath11k-firmware-ipq6018-ddwrt dcb kmod-nft-bridge kmod-nss-wifi-drv
kmod-sched-act-pedit kmod-sched-act-police kmod-sched-act-vlan kmod-sched-ets
kmod-sched-flower kmod-sched-mqprio kmod-sched-mqprio-common kmod-sched-prio
luci-app-qca-ppe-qos luci-i18n-qca-ppe-qos-zh-cn qca-ppe-qos tc-tiny
```

合并上游核心/feed 更新还带来 13 个新增包：

```text
fullconenat-sonic kmod-fs-ntfs kmod-nf-conntrack-bridge
libblobmsg-json20261127 libjson-script20261127 libubox20261127 libubus20261123
libucode20261009 libustream-openssl20260708
luci-app-fullconenat-sonic luci-app-router-tool
luci-i18n-fullconenat-sonic-zh-cn luci-i18n-router-tool-zh-cn
```

以及 7 个被新版本替代的旧条目：`kmod-nft-fullcone`、`libblobmsg-json20260213`、`libjson-script20260213`、`libubox20260213`、`libubus20251202`、`libucode20230711`、`libustream-openssl20201210`。

移除 26 个旧 NSS/SSDK 架构包：

```text
ath11k-firmware-ipq6018 kmod-qca-ssdk nss-eip-firmware kmod-lib-crc32c kmod-nf-log6
kmod-qca-nss-crypto kmod-qca-nss-dp kmod-qca-nss-drv kmod-qca-nss-ecm
kmod-qca-nss-drv-{bridge-mgr,eogremgr,gre,igs,l2tpv2,lag-mgr,map-t,match,mirror,
pppoe,pptp,qdisc,tun6rd,tunipip6,vlan-mgr,vxlanmgr,wifi-meshmgr}
```

原有网络接口名保持 `lan1/lan2/lan3/wan`，`/etc/config/network` 及 PassWall2/NetBird/MaoFan 配置可随 sysupgrade 保留；旧的 `/etc/config/ecm` 等 NSS/ECM 专用配置不再生效。

## 功能增强包（63 个）

当前 6.18 镜像完整保留以下 63 个功能及依赖包（其余 257 个为系统与 6.18 基础包）。

### PassWall2 及依赖（42 个）

- 主程序/翻译：`luci-app-passwall2` 26.12.1-r1、`luci-i18n-passwall2-zh-cn`
- 代理核心：`xray-core` 26.11.9-r1、`sing-box` 1.14.9-r1
- 数据/工具：`geoview`、`v2ray-geoip`、`v2ray-geosite`、`chinadns-ng`、`ip-full`、`resolveip`、`tcping`、`unzip`
- 运行库/工具：`coreutils`、`coreutils-base64`、`coreutils-nohup`、`coreutils-timeout`、`curl`、`libcurl4`、`libnghttp2-14`、`libbpf1`、`libelf1`、`lua`、`liblua5.1.5`、`libyaml`、`lyaml`、`libuci-lua`、`libubus-lua`、`liblucihttp-lua`、`luci-compat`、`luci-lib-base`、`luci-lib-ip`、`luci-lib-jsonc`、`luci-lib-nixio`、`luci-lua-runtime`、`ucode-mod-lua`
- 内核模块：`kmod-nft-socket`、`kmod-nft-tproxy`、`kmod-nf-socket`、`kmod-nf-tproxy`、`kmod-inet-diag`、`kmod-netlink-diag`、`kmod-tun`

### NetBird 及依赖（13 个）

- 主程序/翻译：`luci-app-netbird` 0.2.2-r1、`luci-i18n-netbird-zh-cn`
- `netbird` 0.85.1-r1、`conntrack` 1.4.8-r1
- 内核/运行库：`kmod-wireguard`、`kmod-crypto-kpp`、`kmod-crypto-lib-chacha20`、`kmod-crypto-lib-chacha20poly1305`、`kmod-crypto-lib-curve25519`、`kmod-crypto-lib-poly1305`、`libnetfilter-cthelper0`、`libnetfilter-cttimeout1`、`libnetfilter-queue1`

### MaoFan 主题/仪表盘（5 个）

- `luci-theme-maofan` 1.3.2-r1、`luci-app-maofan` 1.3.2-r1、`maofan-data` 1.3.2-r1、`maofan-stun` 1.3.1-r1、`nlbwmon` 2025.06.02~29236be6-r2

### 简体中文界面（3 个）

- `luci-i18n-base-zh-cn`、`luci-i18n-firewall-zh-cn`、`luci-i18n-package-manager-zh-cn`（另 PassWall2、NetBird、qca-ppe-qos 的中文翻译随各自包提供）

## 本地改动与兼容补丁

- **内核**：`target/linux/generic`、`target/linux/qualcommax` 同步自上游 `VIKINGYFY/immortalwrt` 6.18 栈，包含 6.18.67 补丁集、原生 PPE/EDMA 驱动、6.18 版 `ipq6000-re-ss-01.dts`（PPE/EDMA 节点）及 base-files；`KERNEL_PATCHVER:=6.18`。
- **mac80211**：同步上游 backports 7.2 与 NSS Wi-Fi 补丁（`package/kernel/mac80211`）。
- **核心包同步**：`package/kernel/linux`、`package/kernel/gpio-button-hotplug`、`package/kernel/nat46`、`package/firmware/ath11k-firmware` 同步上游 6.18 版本；新增 `package/qca-nss`、`package/network/config/qca-ppe-qos`、`package/emortal/luci-app-qca-ppe-qos`。
- **移除旧架构**：删除旧 `package/kernel/qca-ssdk`、`package/kernel/qca-nss-dp`、旧 `nss_packages`/`sqm_scripts_nss` feed 及旧 6.12 NSS ECM 补丁。
- **6.18 symvers 修复**：`include/kernel.mk` 的 `collect_module_symvers` 增加按 `modules.order` 匹配 `Module.symvers`（6.18 modpost 输出模块 basename），确保 `ath11k.ko` 能解析 `nss-wifi-drv` 导出的 `nss_wifi_*` 符号。
- **qca-ppe-qos 依赖**：启用 `kmod-sched-act-pedit`、`kmod-sched-ets` 等调度模块。
- **镜像文件名带内核版本**：`include/image.mk` 在 `IMG_PREFIX` 中加入 `k$(LINUX_VERSION)`。
- **功能包本地补丁**：`feeds/luci/luci.mk` 的 `LUCI_UT_MIN_UCODE=2026.01.01`；`feeds/packages/net/sing-box/Makefile` 默认关闭 `SING_BOX_BUILD_NAIVE_OUTBOUND`（均在 `feeds/` 内，重新拉取 feeds 后需重新应用）。合并后 ucode 已升级到 2026.12.13，旧的 glibc const 补丁不再需要。

## 编译方法

```sh
# 拉取并安装 feeds
./scripts/feeds update -a
./scripts/feeds install -a

# 选择 Target: qualcommax / ipq60xx / JDCloud RE-SS-01
# 建议从当前 .config 开始；主要新增包：qca-ppe-qos、luci-app-qca-ppe-qos、
# kmod-nss-wifi-drv、ath11k-firmware-ipq6018-ddwrt、完整 PassWall2/NetBird/MaoFan 配置
make defconfig

make -j8 download
make -j4

# 若在无 root 权限且用户命名空间可用的环境中，最终安装阶段遇到 apk chown EINVAL：
# 先让普通 make -j4 完成包编译，再用用户命名空间 root 完成 rootfs/镜像安装
unshare --user --map-root-user make -j4
```

## 产物与刷写

输出目录：`bin/targets/qualcommax/ipq60xx/`（以下为当前 6.18.67 构建；旧 6.12.123 产物仅留在本地备份）

| 文件 | SHA256 |
|---|---|
| `immortalwrt-k6.18.67-qualcommax-ipq60xx-jdcloud_re-ss-01-squashfs-sysupgrade.bin`（约 60 MB，已有系统升级） | `5dd881cf96d13158c5d981a0878802eba5157d2e087befe7d6a68205763143ec` |
| `immortalwrt-k6.18.67-qualcommax-ipq60xx-jdcloud_re-ss-01-squashfs-factory.bin`（约 60 MB，首次刷入/U-Boot 恢复） | `b923df88a17841938eb177c03c417b9a7556421d642e5e83927171c5a14bab9b` |
| `immortalwrt-k6.18.67-qualcommax-ipq60xx-jdcloud_re-ss-01-initramfs-uImage.itb`（约 61 MB） | `083cc2ae34e21463e4ca6e0ee2582c1db4a6b85037e3dfb18849508351c82eef` |

另附 `sha256sums`、`*.manifest`、`profiles.json`、`config.buildinfo`、`feeds.buildinfo`、`version.buildinfo`。

```sh
scp bin/targets/qualcommax/ipq60xx/immortalwrt-k6.18.67-qualcommax-ipq60xx-jdcloud_re-ss-01-squashfs-sysupgrade.bin root@192.168.1.1:/tmp/
ssh root@192.168.1.1
sha256sum /tmp/immortalwrt-k6.18.67-qualcommax-ipq60xx-jdcloud_re-ss-01-squashfs-sysupgrade.bin
# 5dd881cf96d13158c5d981a0878802eba5157d2e087befe7d6a68205763143ec
sysupgrade -v /tmp/immortalwrt-k6.18.67-qualcommax-ipq60xx-jdcloud_re-ss-01-squashfs-sysupgrade.bin
```

刷后检查：

```sh
uname -a                                # Linux ... 6.18.67
ubus call system board                  # kernel 6.18.67, target qualcommax/ipq60xx
apk info --manifest | wc -l             # 320
apk info -e luci-app-passwall2 luci-app-netbird luci-theme-maofan qca-ppe-qos \
  luci-app-qca-ppe-qos kmod-nss-wifi-drv nss-firmware ath11k-firmware-ipq6018-ddwrt \
  luci-i18n-base-zh-cn xray-core sing-box netbird
lsmod | grep -E 'nss-wifi|mac80211|ath11k|qca8k|wireguard|tun'
# 有线 offload 驱动为内置，查看：
ls /lib/modules/6.18.67/modules.builtin | grep -E 'qca_ppe|qca_edma'
# 服务状态：
/etc/init.d/nss-wifi status
/etc/init.d/qca-ppe-qos status
```

可选启用语言/主题：

```sh
uci set luci.main.lang='zh_cn'
uci set luci.main.mediaurlbase='/luci-static/maofan'
uci commit luci
rm -rf /tmp/luci-indexcache* /tmp/luci-modulecache
/etc/init.d/rpcd reload
```

## 说明

- 6.18 使用上游当前的 PPE/EDMA + NSS Wi-Fi 架构，不是 6.12 上的旧 QCA NSS ECM 数据面；不要同时安装旧 `qca-nss-drv`/`qca-nss-ecm` 包。
- 本仓库产物只使用同一次编译产物与本地 APK；不要使用官方 25.12.2 / snapshot 软件源混装内核模块或执行 `apk upgrade`。
- 本仓库的 `SNAPSHOT` 是自编译版本标签，不自动滚动更新；实际代码/内核/软件包版本记录在 `feeds.buildinfo`、`version.buildinfo`、`*.manifest` 与 `profiles.json` 中。
- 6.18.67 已完成编译、rootfs 校验、镜像打包并已实机刷入；首次使用或后续升级前建议确认启动、网络（lan1-lan3/wan）、无线、PPE 硬件加速、NSS Wi-Fi offload 及 USB 功能。
