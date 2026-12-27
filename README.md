# PonWrt AN7581 固件编译仓库

轻量编译配置仓库；不在仓库内保存 PonWrt 源码。GitHub Actions 每次 clone `pbs05/ponwrt@master` 后编译。

## 机型矩阵

- `unionman_ung00a`：UnionMan UNG00A。
- `nokia_xg-040g-md-ubi`：Nokia XG-040G-MD UBI（140G-MD 别名由固件文件名生成）。

## 内置插件方向

- Nikki Concord `0.1.0-r52`：APK 在 CI 中解包进 rootfs。
- Prism-RS（pig `2.0.0-r115`）：CI 校验 SHA256 后把 rootfs 包解包进 `files/`，并带 sysupgrade 保留规则。
- Tailscale 及其 LuCI 界面（AdGuardHome / FlowProxy 已移除）。
- TR-069：`easycwmp`、`libmicroxml`、`luci-app-easycwmp`（源码在 `packages/`，CI 拷入 `package/easycwmp-local/` 后编译）。
- HomeBox 面板：`luci-app-homebox`（源码在 `packages/`），管理 CI 拉取的 homebox 1.0.1 二进制。
- KSMBD / SMB：`kmod-fs-ksmbd`、`kmod-fs-netfs`、`kmod-fs-smbfs-common`、`ksmbd-server`、`ksmbd-hotplug`、`luci-app-ksmbd`。
- 隧道与存储 kmod：GRE、IPIP、SIT、VXLAN、NTFS3、exFAT、FUSE、loop、USB UAS。
- Wake-on-LAN：`luci-app-wol`、`etherwake`。
- NAS bulk 流量降优先级（`nas-qos`）：nft 按 NAS IP/MAC 打 mark，tc HTB 在 WAN 出口分高优先级类与 NAS 类；可选 IFB 入向整形。默认 `enabled=0`，刷机后在 `/etc/config/nas-qos` 开启并限速。

## NAS QoS 使用要点

- 服务文件：`files/etc/init.d/nas-qos`、`files/etc/config/nas-qos`，workflow 拷贝进源码树 `files/` 后随 rootfs 打包。
- 依赖包：`kmod-sched-core`、`tc-full`、`kmod-ifb`。
- 开启：`uci set nas-qos.global.enabled=1 && /etc/init.d/nas-qos restart`；`upload_kbps` / `download_kbps` 为 0 时只做优先级区分、不限速。
- 注意：已被 flow offload 卸载的连接绕过 tc 队列；若 NAS 流仍走卸载，需要在防火墙规则里把该主机排除出 flowtable。

## 编译编号与固件文件名

- Release 标签：`ponwrt-an7581-YYYYMMDD-<源码短SHA>-r<Actions运行序号>-<机型>`；同日重复编译靠运行序号区分，不会重名覆盖。
- Release 内固件文件统一加同一标签前缀：`<标签>-<原始固件文件名>`。

## 缓存

- `ponwrt/.ccache`：ccache 编译缓存。
- `ponwrt/dl`：源码下载包缓存。
- 首次冷编译需要生成缓存；第二次及以后增量编译依赖缓存命中。
