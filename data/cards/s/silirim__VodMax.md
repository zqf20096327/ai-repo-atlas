# silirim/VodMax

⭐ 91 · Go · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/silirim/VodMax) · [官网](https://vodmax.silirim.com) · 个人维护

**自托管媒体中心：直播电视、IPTV 播放列表与录制管理**

用 Go 编写的自托管媒体中心服务器加多端客户端：聚合 M3U/Xtream Codes 播放列表（限有使用权的来源）与本地影片文件夹，提供 EPG 节目单、时移、按规则 DVR 录制、电影剧集浏览与海量条目的 SQLite 目录。支持 WireGuard 内置 VPN 隧道、加密凭据、家庭多用户档案，并可对 Plex/Jellyfin/Emby 模拟 HDHomeRun 调谐器。可选 AI 助手（内置本地模型、在线 API 或自有服务器）用自然语言生成录制规则与观看推荐。不含任何内容，仅作播放器与媒体中心。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- M3U/Xtream Codes 播放列表与本地文件夹统一管理，支持数十万条目 SQLite 目录
- EPG 节目单、时移回看、按规则 DVR 录制与 multiview 多画面
- 内置用户态 WireGuard VPN 隧道，凭据加密、无遥测
- 可选 AI 助手：内置本地模型 / API key 在线服务 / 自有服务器三种方式

## 适用场景

- 在电视、手机和浏览器上观看自己的 IPTV 直播与录像
- 把 M3U/Xtream 播放列表和本地影片库合并到一个家庭媒体中心
- 用一句话生成录制规则或询问今晚看什么
- 给 Plex/Jellyfin/Emby 或 TiviMate/Kodi 提供调谐器与播放列表接入

## 场景标签

 · 领域:媒体中心/IPTV

## 证据(README 行号)

> L23: VodMax is both: a **server for the home** that keeps the catalog, the guide,
> L54: |✨ **Assistant**|Optional: built in (VodMax downloads and runs the model at home), Claude and other online services
> L194: VodMax **does not provide any content**. It is a player and a media center:

## 星数曲线

```mermaid
xychart-beta
    title "silirim/VodMax 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-30"]
    y-axis "stars" 82 --> 92
    line [83, 84, 85, 86, 87, 89, 90, 91, 91]
```

2026-12-01 83 → 2026-12-30 91（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `b12672c6d44f` · [字段定义](../../DATASET.md)*
