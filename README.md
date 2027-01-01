# OpenWrt x86_64 — honk 软路由固件

ImmortalWrt 25.12 分支 + honk（daeuniverse 官方 feed，含 doona 面板）+
FlowCone（eBPF TCX 的 UDP 全锥形 NAT）+ luci-theme-maofan，
GitHub Actions 云编译；每周检查上游有变化自动构建，也可手动触发。

## 规格

- 目标：x86/64 generic，squashfs，UEFI + Legacy 双镜像
- 分区固定：内核 64MB / rootfs 2048MB（每次构建一致，无损升级的前提）
- 默认 LAN：`192.168.8.1`（仅全新安装；保留配置升级不覆盖）
- root 密码：空密码（`/etc/shadow` 中 root 字段为 `root::`，首次登录后请立即设置）
- 内核 6.12 自带 BTF + BTF 模块信息（honk / FlowCone CO-RE eBPF 必需）
- honk 从最新 release tag 源码构建；FlowCone 固定到最新 release tag 源码构建

## 自动构建触发条件

定时任务每周一 03:17（北京时间）检查三项，任一与**最近一次 Release 说明**不一致就构建：

- ImmortalWrt `openwrt-25.12` 分支头
- honk 最新 release tag（`v*`，排除 debug）
- FlowCone 最新 release tag（`flowcone_*`）

三项都没变则跳过；手动 Run workflow 永远构建。

## 插件与优化（与 honk 协同，不重复接管）

- honk + luci-app-honk + doona，geo 数据随包
- **FlowCone**（`flowcone` + `nat6` + `luci-app-flowcone`，LuCI「网络 → FlowCone」）：
  UDP 全锥形 NAT（IPv4 默认开；IPv6 NAT66 默认关，WAN IPv6 原样不动）。
  eBPF TCX 挂在 WAN 出/入方向，自动注入 fw4 规则；TCP / 普通 ICMP 仍走系统防火墙。
  已替代 fw4 自带的 nft-fullcone（UCI `fullcone` 关掉，避免两套 fullcone 抢同一批 UDP 流；
  ImmortalWrt 的 firewall4 仍会把 `kmod-nft-fullcone` 作为依赖打进镜像，但运行时不启用）。
- **TUN 就绪**：`kmod-tun`（`/dev/net/tun`，开机自动加载）+ `rp_filter=2`，
  honk 可切 `datapath.tun`，FlowCone 也可接管 tun / WireGuard 链路
- UPnP/NAT-PMP（secure 模式）、BBR + fq、irqbalance、Packet Steering、
  conntrack / socket 缓冲区 / softirq backlog 调优
- SQM/cake（默认关，按带宽在 LuCI 里开）、Watchcat、DDNS、nlbwmon、
  ttyd、WireGuard、iperf3、chrony、collectd、常见 x86/USB 网卡驱动
- 故意不开：流量卸载（会绕过 honk 的 TC/eBPF 钩子）、TurboACC、
  AdGuard/SmartDNS 类（与 honk 的 DNS 重复接管）
- 双栈保留，WAN IPv6 不动

## 刷机与无损升级

- 全新安装：把 `*combined*.img.gz`（UEFI 用 `*combined-efi*.img.gz`）写盘
- 无损升级：LuCI「系统 → 备份/升级」上传同款 combined 镜像，
  **勾选保留配置**。honk 配置/订阅（`/etc/honk`）、全部 UCI 配置（含 FlowCone）、
  root 密码都会保留；插件都烘焙在固件里，升级不丢。
- 回滚：刷回上一个 Release 的镜像，同样保留配置。

## 首次使用

1. 浏览器打开 `192.168.8.1` 登录 LuCI（maofan 主题），root 为空密码直接登录，
   登录后先到「系统 → 管理权」设置 root 密码。
2. 确认 FlowCone 已运行：LuCI「网络 → FlowCone」，或 SSH 里
   `/etc/init.d/flowcone status`；状态异常时先看 `logread -e flowcone`。
3. 「服务 → honk」里启用服务前，先到 doona 面板
   （`http://192.168.8.1:9527/`）建管理员账号、加订阅和分流规则。
   honk 默认不自启，配置好再打开开机自启。
4. WAN 若是 PPPoE，在「网络 → 接口」里改 wan 协议填账号。

## honk 切到 TUN 数据面（可选）

默认是 TC eBPF 数据面（Linux 6.12+，性能最好，推荐）。确实需要 TUN 时，
在 `/etc/honk/config.dae` 里改用（`nfqueue_enable: false` + `datapath.tun`）：

```dae
global {
    nfqueue_enable: false
    log_level: info
    dial_mode: domain
    bootstrap_resolver: '223.5.5.5:53'
}
datapath {
    tun {
        name: honk0
        address4: 198.18.0.1/32
        table: 202
        rule_priority: 10000
        capture {
            0.0.0.0/0
        }
    }
}
```

TUN 模式不支持 `mac()` 规则和非零路由 mark；镜像已带 `/dev/net/tun` 与
`net.ipv4.conf.all.rp_filter=2`，无需再改内核参数。

## 注意事项

- 不要用 apk 安装内核模块（自编内核 ABI 与官方源不一致）；
  用户态软件包可以装，honk 也可从 daeuniverse 源单独升级。
- FlowCone 与 honk 都是 eBPF/TC 数据面：FlowCone 挂 TCX 链尾且保留既有报文标记，
  设计上可与 honk 共存；若遇到异常，先在 LuCI 里停用其中一个定位。
- FlowCone 只做 UDP（及引用 UDP 的 ICMP 差错）全锥形；需要 TCP 全锥形可临时把
  `firewall.@defaults[0].fullcone` 设回 1（不推荐与 FlowCone 同时开）。
- 定时任务只对默认分支生效；Fork 仓库需先在 Actions 页启用 workflow。公共仓库
  60 天无提交活动 GitHub 会停用 schedule。
