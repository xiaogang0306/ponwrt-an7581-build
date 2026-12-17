# PonWrt AN7581 固件编译仓库

轻量编译配置仓库；不在仓库内保存 PonWrt 源码。GitHub Actions 每次 clone `pbs05/ponwrt@master` 后编译。

## 机型矩阵

- `unionman_ung00a`：UnionMan UNG00A。
- `nokia_xg-040g-md-ubi`：Nokia XG-040G-MD UBI（140G-MD 别名由固件文件名生成）。

## 内置插件方向

- Nikki Concord `0.1.0-r52`：APK 在 CI 中解包进 rootfs。
- AdGuardHome、Tailscale 及其 LuCI 界面。
- KSMBD / SMB：`kmod-fs-ksmbd`、`kmod-fs-netfs`、`kmod-fs-smbfs-common`、`ksmbd-server`、`ksmbd-hotplug`、`luci-app-ksmbd`。
- 隧道与存储 kmod：GRE、IPIP、SIT、VXLAN、NTFS3、exFAT、FUSE、loop、USB UAS。
- Wake-on-LAN：`luci-app-wol`、`etherwake`。

> Prism 是 ZWRT 源码内插件；AN7581 上游 feeds 是否提供该包需在首次 `feeds install` 后确认，因此草稿未先写入 AN7581 配置。

## 缓存

- `ponwrt/.ccache`：ccache 编译缓存。
- `ponwrt/dl`：源码下载包缓存。
- 首次冷编译需要生成缓存；第二次及以后增量编译依赖缓存命中。
