# ImmortalWrt-OpenWRT-CI (Redmi AX6 / `redmi_ax6-stock`)

专为 **红米 AX6（Redmi AX6 / Qualcomm IPQ8071A / `redmi_ax6-stock` 118MB 大分区布局）** 打造的独立云编译仓库。

本项目基于个人标准母版 [RE-CS-07-HWRT](https://github.com/bluehj777/RE-CS-07-HWRT) 派生，紧跟上游 [VIKINGYFY/immortalwrt](https://github.com/VIKINGYFY/immortalwrt)（`owrt` 分支），针对红米 AX6 **无物理 USB 口、512 MB 内存、三分区合并 118 MB NAND** 的硬件特征进行了深度无损瘦身、无线/有线全硬件卸载调优与在线升级安全加固。

---

## 一、 源码架构与硬件加速特性

- **上游源码**：`https://github.com/VIKINGYFY/immortalwrt.git`（`owrt` 分支，Linux `6.18` 内核 + OpenSSL `3.5.x` + 纯血 `firewall4 / nftables`）
- **分区与刷机目标锁定（`redmi_ax6-stock`）**：
  - 严格锁定 `CONFIG_TARGET_DEVICE_qualcommax_ipq807x_DEVICE_redmi_ax6-stock=y`，完美匹配刷入三分区合并 `redmi-ax6-mibib.bin`（`mtd9 "rootfs"` = `118 MB`）及改版 Web U-Boot 的机器
  - 内置 **`platform.sh` 合并大分区在线升级防呆补丁**：自动检测 `rootfs_1` 是否存在，杜绝因残留 `flag_boot_rootfs=1` 误刷不存在分区导致在线升级失败，打通改版 U-Boot Web 直刷 `*-factory.ubi` 与 LuCI/SSH 在线直刷 `*-sysupgrade.bin` 双通道
- **满血双频 WiFi 6 与硬件加速**：
  - **无线射频与硬件卸载**：完整保留片内 AHB `ath11k` + `ipq-wifi-redmi_ax6` + `kmod-nss-wifi-drv`（默认启动 NSS `12.5` 固件卸载无线与转发数据面）+ `wpad-openssl`（支持 WPA3 与 `802.11k/v/r` 无缝漫游）
  - **有线加速与 NAT**：原生 **Qualcomm PPE 硬件流量卸载** + `luci-app-qca-ppe-qos` 硬件队列管理 + **SONiC FullCone NAT**（原生挂载 `nftables`）+ **TCP BBR** 拥塞控制
- **512MB 内存专项优化与深度瘦身**：
  - **ZRAM (`zstd`) 内存压缩交换**：内置 `zram-swap` 并将默认压缩器由 `lzo-rle` 升级为高压缩比 **`zstd`**，并发运行 `HomeProxy (sing-box)` + `Tailscale` + `frpc` + `OpenConnect` 稳如泰山
  - **无 USB 彻底瘦身**：显式覆盖剔除高通平台默认强拉的全部 `kmod-usb*`、`automount`、`e2fsprogs`、`f2fs-tools`、外置磁盘文件系统、`kmod-ath11k-pci` 及 `Samba4` / 打印 / 5G 模组组件（省去 `dbus`/`avahi` 等常驻内存），仅保留片载闪存专用 `nand-utils`
- **双包管理格式支持（`PKG_FMT`）**：
  - 手动触发构建时可自由选择输出 **`ipk`（默认，`opkg`）**、**`apk`（`apk-tools`）** 或 **`both`（双机并行同时构建 IPK 与 APK 两套固件及独立缓存）**

---

## 二、 系统预设与开箱即用优化

- **基础管理与无线信息**：
  - 默认管理地址：`http://192.168.88.1` 或 `https://192.168.88.1`（HTTP 80 / HTTPS 443 双栈监听，不强制跳转，内置 RSA 2048 位自签名证书与私网访问放行）
  - 默认用户名 / 密码：`root` / 无密码（主机名：`HWRT`）
  - 默认双频 WiFi 6：**`HWRT-2G`** / **`HWRT-5G`**（密码均为 `12345678`，国家码 `CN`）
- **界面与菜单规范**：
  - 采用 Argon `openwrt-25.12` 原生蓝紫主题（空白登录背景），区分登录页精简页脚与后台右下角编译日期 + Lua 兼容状态标识
  - 将 **「重启」提级至左侧一级主菜单（「退出」正上方，醒目红色图标）**；统一服务菜单命名（`frp Client` / `frp 客户端`、`WOL Ultra` / `网络唤醒`、`natmapt` 归入「服务」）
- **关键服务调优**：
  - **Tailscale 防断流保护**：底层默认注入 `TS_DEBUG_DISABLE_SRC_VALID_MARK=1` 防止篡改 `src_valid_mark`（`tailscale#19860`），同时默认勾选禁用防火墙配置（`disable_fw_config='1'` / `--netfilter-mode=off`），避免大内网 CGNAT（`100.64.0.0/10`）环境下拦截路由器本机透明代理流量
  - **UPnP 双场景自适应**：默认开启 UPnP IGD & PCP/NAT-PMP，上下行速率置 `0` 动态读取真实 WAN 速率，兼顾公网与大内网拨号
  - **安全与细节**：网页终端 `ttyd` 默认关闭（按需网页勾选即开）；默认取消 DNS 重绑定保护；网络诊断默认地址改为 `www.baidu.com`；HomeProxy 连通性检测精简为百度与 Google；修复 DDNS 日志框滚动

---

## 三、 软件包分层与自建软件源设计

- **固件核心内置 (`=y`)**：
  - 集成 Argon 主题、HomeProxy（配套 `sing-box` 与 `.srs` 二进制规则集）、Tailscale（原生 JS 社区版）、OpenConnect、DDNS（内置 Cloudflare / DNSPod / DNSPod-v3 / 阿里云 / 华为云）、frp 客户端、UPnP、网络唤醒（WOL Ultra）、在线终端监控（Onliner）、定时重启、释放内存、TTYD、uHTTPd 管理、FullCone NAT、PPE QoS、ZRAM (`zstd`) 及常用排障工具（`nand-utils`、`htop`、`vim`、`curl`、`wget-ssl`、`jq`、`tcpdump`、`iperf3-ssl`、`openssh-sftp-server`）。
- **全场景按需扩展包 (`=m`，放入 `redmi-ax6` 自建源按需安装)**：
  - **代理与分流备选**：PassWall2（含 `xray-core`，支持 XHTTP 等新协议）、OpenClash、Nikki、MosDNS、SmartDNS
  - **三大运营商 IPTV 全家桶**：`rtp2httpd`（电信/联通/移动 FCC 秒换台与 RTSP 回看代理）、`msd_lite`、`udpxy`、`xupnpd`、`omcproxy`（含移动 IPv6 MLDv2 组播）、`igmpproxy`、`smcroute` 及 `macvlan`/`ipvlan`/RTSP NAT 穿透内核模块
  - **扩展网络与系统工具**：Lucky、EasyTier、ZeroTier、NATMap、Socat、MWAN3、WireGuard、VPNC、Relay 中继、Keepalived、SQM、ACME、微信推送、banIP、ARP 绑定、KMS、CPU 频率调节、Argon 配置器、进阶设置、`irqbalance` 等
- **自建源隐私保护与官方补充源**：
  - 固件内默认使用隐私占位域名 `xxx.xxxx.xxx`；刷机后在 SSH 执行 **`set-mirror <您的真实域名>`** 即可一键替换为私有软件源（自动兼容 `opkg` 与 `apk`）
  - 同时为 `APK` 固件自动配置官方稳定版 `packages-25.12` 纯用户态补充源，为 `IPK` 固件在 `customfeeds.conf` 预置带注释的 `packages-24.10` 补充源备忘

---

## 四、 刷机与日常使用注意事项

1. **固件文件分工（切勿混刷）**：
   - **改版 Web U-Boot 网页刷机（`192.168.1.1`）**：刷入 **`*-redmi-ax6-stock-squashfs-factory.ubi`**；
   - **系统内升级（LuCI 网页「备份与升级」/ SSH `sysupgrade` 命令）**：刷入 **`*-redmi-ax6-stock-squashfs-sysupgrade.bin`**。
2. **老版本固件远程 / 在线升级前排雷**：若从早期未打防呆补丁的老固件通过 `sysupgrade` 升入本固件，升级前请务必在 SSH 先执行 `fw_setenv flag_boot_rootfs 0 && fw_setenv flag_last_success 0`，确保老固件升级脚本写入 `mtd9 "rootfs"`；跨大版本内核（如 `6.12 -> 6.18`）请勿全量保留旧 `/etc`，建议使用 `-n` 全新配置或 `-f` 仅导入最小拨号/SSH/DDNS/Tailscale 保活配置。
3. **切勿禁用 `nss-wifi` 启动项，且刚开机前 2 分钟内勿立刻重启**：
   - 本分支下 `ath11k_ahb` 由 `/etc/init.d/nss-wifi` 在拉起 NSS 固件后按序加载，禁用该启动项会导致重启后无线网卡不加载；
   - 上游 `nss-wifi` 内置 120 秒防死机熔断保护：每次开机前 2 分钟内若再次软重启或断电，会残留 `/etc/nss-wifi.pending` 并在下次开机跳过无线 NSS 卸载（表现为「状态 -> 概览」WiFi 上网时 `NSS: 0/2048` 始终不变，且系统日志提示 `offload skipped`）。若误触发，执行 **`rm -f /etc/nss-wifi.pending && reboot`** 并等待开机满 2 分钟即可恢复满血卸载。
4. **开启 5GHz 满血 `160MHz` 建议**：首次开机默认 `HE80` + `auto` 信道以确保最佳兼容性并避开 DFS 雷达静默检测；进入后台后可将 5GHz 设为 **`HE160` + 固定 `36 / 40 / 44 / 48` 信道** 跑满 2402 Mbps 协商速率。
5. **802.11s 无线 Mesh 说明**：默认加载高性能 NSS `12.5` 固件；若需组建 `802.11s` 无线 Mesh，可执行 `uci set nss-wifi.general.firmware='11.4'; uci commit nss-wifi; reboot` 切换至 `11.4` 固件线。

---

## 五、 GitHub Actions 工作流说明（全手动触发）

| 工作流名称 | 文件路径 | 用途与触发时机 |
| :--- | :--- | :--- |
| **`QCA-ALL`** | `.github/workflows/QCA-ALL.yml` | **主力正式固件编译入口**：手动选择 `ipk` / `apk` / `both` 编译并自动发布 GitHub Releases |
| **`WRT-TEST`** | `.github/workflows/WRT-TEST.yml` | **配置核验与排错入口**：默认勾选 `TEST=true`，约 3~5 分钟快速生成并导出最终 `.config` |
| **`WRT-CORE`** | `.github/workflows/WRT-CORE.yml` | **公用编译核心流水线**：供上述入口内部调用（含宿主 Rust/Go/LLVM 加速与缓存世代轮替） |
| **`Auto-Clean`** | `.github/workflows/Auto-Clean.yml` | **旧版本清理**：手动触发清理过期 Releases（保留最新 9 个）与运行日志，完成后联动触发 `QCA-ALL` |
| **`Cache-Clean`** | `.github/workflows/Cache-Clean.yml` | **编译缓存清空**：仅在怀疑缓存污染、需彻底重建交叉编译工具链时手动触发 |
