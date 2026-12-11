# antoinekh/nokia-sr-skills

⭐ 10 · Shell · MIT · 推送 2026-12-01 · [GitHub](https://github.com/antoinekh/nokia-sr-skills) · 个人维护

**教 AI agent 操作 Nokia SR OS/SR Linux 网络操作系统的技能插件**

面向 Claude Code 与 OpenCode 的 skill 插件，通过 SKILL.md 与脚本向 agent 注入 Nokia 两款网络操作系统的操作知识：区分 NOS、按需从 Nokia 官方仓库下载对应版本 YANG 模型并缓存、识别软件版本、解析各配置格式、给出 NETCONF/MD-CLI/gNMI 操作要点；可选依赖 gnmic 与 python3 生成 paths.csv 叶子路径索引。另指向 srpls 语言服务器；YANG 模型不随插件分发，受 Nokia 许可约束。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- NOS 检测：从文件、配置或在线设备区分 SR OS 与 SR Linux
- ensure-yang.sh 按需下载并缓存对应版本 YANG 模型，最多 4 路并行
- 可用 gnmic 0.45.0+/Docker 与 python3 生成 paths.csv 路径索引
- 同时支持 Claude Code、OpenCode 及通用 Agent Skills 目录布局

## 适用场景

- 让 agent 通过 NETCONF/gNMI 检查和操作 Nokia SR 系列设备
- 离线检索特定版本 SR OS/SR Linux 的 YANG 路径与取值
- 为 Claude Code 安装网络运维领域技能

## 场景标签

 · 领域:网络运维/Agent 技能

## 证据(README 行号)

> L3: A skill plugin for Claude Code and OpenCode that teaches the agent how to inspect and operate Nokia's two SR network
> L34: - **On-demand YANG models** - `ensure-yang.sh [--no-index] <nos> <version>...` checks a dedicated local cache (`~/.

## 星数曲线

```mermaid
xychart-beta
    title "antoinekh/nokia-sr-skills 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-11"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-05 10 → 2026-12-11 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `d74823c94393` · [字段定义](../../DATASET.md)*
