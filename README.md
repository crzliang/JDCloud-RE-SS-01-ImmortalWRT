# OWRT-ipq60xx-jdcloud_re-ss-01

面向 **JDCloud RE-SS-01（Qualcomm IPQ6000）** 的 ImmortalWrt 自编译固件仓库，保留满血 QCA NSS 硬件加速，并在默认固件基础上加入了 PassWall2、NetBird、MaoFan 主题/仪表盘和简体中文界面。

## 分支说明（原始说明）

- `main` 为高通专用，无法编译其他平台，带满血 NSS 驱动。
- `owrt` 为多平台通用，可编译高通平台，但没有 NSS 驱动。
- 原始项目：<https://github.com/VIKINGYFY/immortalwrt>
- 高通部分源码取自：
  - <https://github.com/LiBwrt/openwrt-6.x>
  - <https://github.com/qosmio/openwrt-ipq>
  - <https://github.com/King-Of-Knights/openwrt-6.x>

## 上游仓库与版本

### 本仓库与基础项目

| 项目 | 地址 | 说明 |
|---|---|---|
| 当前定制仓库 | <https://github.com/billypala/OWRT-ipq60xx-jdcloud_re-ss-01> | 本仓库 origin |
| 原始 ImmortalWrt 分支 | <https://github.com/VIKINGYFY/immortalwrt> | 基于其 `main`（高通 + NSS）分支快照 |
| 内核源码 | <https://www.kernel.org/> | Linux **6.12.123**（6.12 LTS） |
| 内核补丁集参考 | <https://github.com/openwrt/openwrt> `openwrt-25.12` | 同步/适配其 6.12 通用与 qualcommax 补丁集 |

### 软件源（feeds）及固定提交

来源见 [feeds.conf.default](feeds.conf.default)，本次构建实际提交记录在 `feeds.buildinfo`：

| Feed | 仓库 | 固定提交 |
|---|---|---|
| nss_packages | <https://github.com/qosmio/nss-packages.git> | `0d970dbf0185e3f53709bd803e8a466598023c57` |
| sqm_scripts_nss | <https://github.com/qosmio/sqm-scripts-nss.git> | `4b4ed8639229be5e70cf94b73cdf7dbc09e66d5d` |
| packages | <https://github.com/immortalwrt/packages.git> | `1b1c520da8b5249c6c902e42bf6685c21c5e4d55` |
| luci | <https://github.com/immortalwrt/luci.git> | `5ee584a3bab1e8766c1adc9e0aae260ee766584d` |
| routing | <https://github.com/openwrt/routing.git> | `ea8633da9c461a9bdc62a0323439d31180762e03` |
| telephony | <https://github.com/openwrt/telephony.git> | `06feffc2c154993f555b43756ef7db6dd7e58225` |
| video | <https://github.com/openwrt/video.git> | `55ed35b106afe87ce287fc5362509460d395a80f` |

### 第三方软件包仓库

| 仓库 | 地址 | 固定提交 / 版本 | 集成位置 |
|---|---|---|---|
| PassWall2 | <https://github.com/Openwrt-Passwall/openwrt-passwall2> | `432261c`（`luci-app-passwall2` 26.12.1-r1） | `package/luci-app-passwall2/` |
| NetBird LuCI | <https://github.com/looong-cat/luci-app-netbird> | `5006f38`（v0.2.2） | `package/luci-app-netbird/` |
| MaoFan 主题/仪表盘 | <https://github.com/huladabang/luci-theme-maofan> | `b462e42`（v1.3.2） | `package/maofan/` |

第三方包已复制进源码树，不依赖公共 SourceForge/官方 snapshot 软件源；公共源与本自编译固件的内核/ABI 不匹配，不能直接混用或 `apk upgrade`。

## 当前固件信息

| 项目 | 值 |
|---|---|
| Target / Subtarget | `qualcommax` / `ipq60xx` |
| Device | `jdcloud_re-ss-01`（JDCloud RE-SS-01） |
| 内核 | Linux **6.12.123** |
| 内核 vermagic | `08ad1c2990b6a2eec7a152e5ac68a01d` |
| 固件版本标识 | ImmortalWRT SNAPSHOT `r0-010f2ba` |
| 预装软件包总数 | **324**（上游默认 261 + 本次新增 63） |
| 镜像文件名 | 自动带内核版本，如 `immortalwrt-k6.12.123-qualcommax-ipq60xx-jdcloud_re-ss-01-squashfs-sysupgrade.bin` |

镜像命名由 `include/image.mk` 中的 `IMG_PREFIX` 自动拼接 `k$(LINUX_VERSION)`；升级内核后重新编译，文件名会自动随内核版本变化。镜像内 `manifest` 的 `kernel` 条目、`profiles.json` 中的 `version` / `vermagic` 也同样记录内核版本。

## 新增软件包（63 个）

以下为相对上游默认 261 个包新增的 63 个包（新增后共 324 包）。

### PassWall2 及依赖（42 个）

- 主程序/翻译：`luci-app-passwall2` 26.12.1-r1、`luci-i18n-passwall2-zh-cn`
- 代理核心：`xray-core` 26.11.9-r1、`sing-box` 1.14.9-r1
- 数据/工具：`geoview`、`v2ray-geoip`、`v2ray-geosite`、`chinadns-ng`、`ip-full`、`resolveip`、`tcping`、`unzip`
- 运行库/工具：`coreutils`、`coreutils-base64`、`coreutils-nohup`、`coreutils-timeout`、`curl`、`libcurl4`、`libnghttp2-14`、`libbpf1`、`libelf1`、`lua`、`liblua5.1.5`、`libyaml`、`lyaml`、`libuci-lua`、`libubus-lua`、`liblucihttp-lua`、`luci-compat`、`luci-lib-base`、`luci-lib-ip`、`luci-lib-jsonc`、`luci-lib-nixio`、`luci-lua-runtime`、`ucode-mod-lua`
- 内核模块：`kmod-nft-socket`、`kmod-nft-tproxy`、`kmod-nf-socket`、`kmod-nf-tproxy`、`kmod-inet-diag`、`kmod-netlink-diag`、`kmod-tun`

完整列表：

```text
chinadns-ng coreutils coreutils-base64 coreutils-nohup coreutils-timeout curl
geoview ip-full libbpf1 libcurl4 libelf1 liblua5.1.5 liblucihttp-lua
libnghttp2-14 libubus-lua libuci-lua libyaml lua luci-app-passwall2
luci-compat luci-i18n-passwall2-zh-cn luci-lib-base luci-lib-ip
luci-lib-jsonc luci-lib-nixio luci-lua-runtime lyaml resolveip sing-box tcping
ucode-mod-lua unzip v2ray-geoip v2ray-geosite xray-core
kmod-inet-diag kmod-netlink-diag kmod-nf-socket kmod-nf-tproxy
kmod-nft-socket kmod-nft-tproxy kmod-tun
```

### NetBird 及依赖（13 个）

- `luci-app-netbird` 0.2.2-r1、`luci-i18n-netbird-zh-cn`
- `netbird` 0.85.1-r1
- 内核/网络依赖：`kmod-wireguard`、`kmod-crypto-kpp`、`kmod-crypto-lib-chacha20`、`kmod-crypto-lib-chacha20poly1305`、`kmod-crypto-lib-curve25519`、`kmod-crypto-lib-poly1305`、`conntrack`、`libnetfilter-cthelper`、`libnetfilter-cttimeout`、`libnetfilter-queue`

### MaoFan 主题/仪表盘（5 个）

- `luci-theme-maofan` 1.3.2-r1
- `luci-app-maofan` 1.3.2-r1
- `maofan-data` 1.3.2-r1
- `maofan-stun` 1.3.1-r1
- `nlbwmon`（用于 MaoFan 流量统计；未装时自动回退内核 conntrack 统计）

### 简体中文界面（3 个）

- `luci-i18n-base-zh-cn`
- `luci-i18n-firewall-zh-cn`
- `luci-i18n-package-manager-zh-cn`

（PassWall2、NetBird 的中文翻译包分别列在上面对应分组中；语言由 `CONFIG_LUCI_LANG_zh_Hans=y` 启用。）

## 本地改动与兼容补丁

- 内核由 6.12.71 升级到 **6.12.123**；`target/linux/qualcommax/config-6.12` 由 `make kernel_oldconfig` 更新。
- `target/linux/generic` 与 `target/linux/qualcommax/patches-6.12` 采用官方 OpenWrt `openwrt-25.12` 刷新后的补丁栈，并保留/重定位了本机型的 NSS 补丁；旧 PassWall 已替换为 PassWall2（不再包含 `luci-app-passwall`）。
- NSS 驱动适配新内核 API：`netns_local` → `netns_immutable`（`qca-nss-clients` 与 nat46）。
- `mac80211`：加入 `310-backports-handle-sk_requests_wifi_status-upstream-backport.patch`，移除已不适用的 `210-wireless_netns_local_backport.patch`。
- `sing-box`：默认关闭 `SING_BOX_BUILD_NAIVE_OUTBOUND`，避免拉取 Chromium/libcronet/clang。
- ucode 主机编译：`package/utils/ucode/patches/130-fix-const-warnings-for-glibc.patch` 修复新 glibc 下 `-Werror=discarded-qualifiers`。
- LuCI 当前 feed 与新 ucode 版本差：本地 `feeds/luci/luci.mk` 中 `LUCI_UT_MIN_UCODE` 临时下调为 `2026.01.01`（若重新执行 `feeds update` 需重新处理）。
- 产物文件名带内核版本：`include/image.mk` 中 `IMG_PREFIX` 加入 `k$(LINUX_VERSION)`。

## 编译方法

```sh
# 拉取并安装 feeds
./scripts/feeds update -a
./scripts/feeds install -a

# 选择 Target: qualcommax / ipq60xx / JDCloud RE-SS-01
# 并勾选上述软件包（当前 .config 已包含）
make defconfig

# 下载并编译（按 CPU 核数调整 -j）
make -j8 download
make -j4

# 若在无 root 权限且用户命名空间可用的环境中，最终安装阶段遇到 apk chown EINVAL：
# 先让普通 make -j4 完成包编译，再用用户命名空间 root 完成 rootfs/镜像安装
unshare --user --map-root-user make -j4
```

## 产物与刷写

输出目录：`bin/targets/qualcommax/ipq60xx/`

- `immortalwrt-k<内核版本>-qualcommax-ipq60xx-jdcloud_re-ss-01-squashfs-sysupgrade.bin`：已有相同/兼容系统时 `sysupgrade`（默认保留配置）
- `immortalwrt-k<内核版本>-qualcommax-ipq60xx-jdcloud_re-ss-01-squashfs-factory.bin`：首次刷机/U-Boot 恢复
- `immortalwrt-k<内核版本>-qualcommax-ipq60xx-jdcloud_re-ss-01-initramfs-uImage.itb`：initramfs/救援
- `sha256sums`、`*.manifest`、`profiles.json`

```sh
scp bin/targets/qualcommax/ipq60xx/immortalwrt-k6.12.123-qualcommax-ipq60xx-jdcloud_re-ss-01-squashfs-sysupgrade.bin root@192.168.1.1:/tmp/
ssh root@192.168.1.1
sha256sum /tmp/immortalwrt-k6.12.123-qualcommax-ipq60xx-jdcloud_re-ss-01-squashfs-sysupgrade.bin
sysupgrade -v /tmp/immortalwrt-k6.12.123-qualcommax-ipq60xx-jdcloud_re-ss-01-squashfs-sysupgrade.bin
```

刷后检查：

```sh
uname -a                                # Linux ... 6.12.123
ubus call system board                  # kernel 6.12.123, target qualcommax/ipq60xx
apk info --manifest | wc -l             # 324
apk info -e luci-app-passwall2 luci-app-netbird luci-theme-maofan \
  luci-i18n-base-zh-cn xray-core sing-box netbird
lsmod | grep -E 'qca_nss|ecm|mac80211|ath11k|wireguard|^tun|nft_socket'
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

- 本仓库产物只使用同一次编译产物与本地 APK；不要使用官方 25.12.2 / snapshot 软件源混装内核模块或执行 `apk upgrade`。
- 本仓库的 `SNAPSHOT` 是自编译版本标签，不自动滚动更新；实际代码/内核/软件包版本固定记录在 `feeds.buildinfo`、`version.buildinfo`、`*.manifest` 与 `profiles.json` 中。
