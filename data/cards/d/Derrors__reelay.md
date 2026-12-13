# Derrors/reelay

⭐ 44 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Derrors/reelay) · [官网](https://derrors.github.io/reelay/) · 个人维护 · 中文 README

**自托管工具：把 Telegram 影视资源转存整理进 115 网盘媒体库**

Reelay 是自托管的 Telegram → 115 资源整理工具，面向在 NAS 或家用服务器上运行的用户。它用个人 Telegram 账号监听指定来源，通过 AI 或规则识别片名、季集与版本，经人工审批或规则放行后转存到 115 网盘，并按 Jellyfin/Emby 命名规范整理入库。提供 Web 管理台、Telegram 控制 Bot 与 MCP 三种入口，支持插件扩展与 amd64/arm64 Docker 部署；不提供资源搜索、播放器或网盘挂载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI/规则识别资源并经审批或规则放行，支持识别结果修正与重识别
- 按季追剧订阅新集，追更插件查看缺集与提醒
- 转存前记录检查点，结果不明先核验，不盲目重复提交
- 支持 MCP 入口与 amd64/arm64 Docker 部署

## 适用场景

- 在 NAS 上自动转存 Telegram 频道里的影视资源并整理入库
- 订阅追剧，自动放行新集并提醒缺集
- 对接 Jellyfin/Emby 建立规范命名的媒体库

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L23: Reelay 是一个**自托管的 Telegram → 115 资源整理工具**，适合在 NAS 或家用服务器上运行。它用你自己的 Telegram 账号监听指定来源，识别片名、季集和版本，经人工确认或按规则放行后转存、核验并整理
> L31: - **识别与筛选**：AI / 规则识别，TMDB 匹配，支持 115 分享和电驴链接，按来源设置过滤条件。
> L35: - **自动整理**：分类、命名模板、整理预览与重复版本处理，方便对接 Jellyfin / Emby 的命名习惯。

## 星数曲线

```mermaid
xychart-beta
    title "Derrors/reelay 星数(近 4 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-11-30", "2026-12-13"]
    y-axis "stars" 38 --> 45
    line [39, 40, 41, 44]
```

2026-11-14 39 → 2026-12-13 44（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `369e20a56bed` · [字段定义](../../DATASET.md)*
