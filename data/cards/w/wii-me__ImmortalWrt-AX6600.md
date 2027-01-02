# wii-me/ImmortalWrt-AX6600

⭐ 5 · Shell · MIT · 推送 2026-12-31 · [GitHub](https://github.com/wii-me/ImmortalWrt-AX6600) · 个人维护 · 中文 README

**AI 自动维护的京东云雅典娜 AX6600 路由器 ImmortalWrt 定制固件**

基于 VIKINGYFY/immortalwrt（owrt 分支）构建的京东云无线宝雅典娜 AX6600（IPQ6010 / 1GB RAM / eMMC）路由器固件仓库，由 AI 全流程托管维护：每日巡检上游源码、分层评估升级必要性、按需触发 GitHub Actions 云编译并自动撰写中文更新日志。固件内置 Honk eBPF 透明代理、Tailscale、三频免 DFS 信道、Samba4 共享盘、USB 风扇温控与 Carbon 主题，每次发布并行提供有/无 Docker 两个版本，刷入前需先刷 U-Boot 并扩容分区表至 rootfs ≥ 256 MB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- AI 全流程自动巡检上游、评估升级并触发云编译与中文更新日志
- Honk (eBPF) 透明代理 + Tailscale + IPv6 三模开关
- 三频免 DFS 出厂信道、eMMC 寿命保护与 USB 风扇温控
- 有/无 Docker 双版本固件并行发布

## 适用场景

- 为京东云雅典娜 AX6600 刷入定制 ImmortalWrt 固件
- 家用路由上运行 eBPF 透明代理与 Tailscale 远程组网
- eMMC 扩容后用作轻量 Docker 与 Samba4 共享盘

## 场景标签

 · 领域:网络设备/固件

## 证据(README 行号)

> L14: > **本项目由 AI 全流程托管与智能判断升级**
> L70: - **Honk 透明代理**：内置外置 `vmlinux-btf`（兼顾 6 MiB 内核分区限制与完整 eBPF CO-RE 支持）、`honk` + `luci-app-honk` + `v2ray-geoip`/`geos
> L72: - **Docker、Samba4 与存储**：`dockerd` + `docker-compose` + `luci-app-dockerman`（仅 **有 Docker 版** 内置）+ `samba4-server` +

## 星数曲线

```mermaid
xychart-beta
    title "wii-me/ImmortalWrt-AX6600 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-30 4 → 2027-01-02 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `46770b1bbd5e` · [字段定义](../../DATASET.md)*
