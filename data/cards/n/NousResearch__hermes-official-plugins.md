# NousResearch/hermes-official-plugins

⭐ 889 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/NousResearch/hermes-official-plugins) · [官网](https://hermes-agent.nousresearch.com/docs/plugins) · 组织维护

**Hermes Agent 官方插件集：一条命令接入各种平台与服务**

Nous Research 维护的 Hermes Agent 官方插件仓库，涵盖 Home Assistant、Spotify、微信/QQ 网关、Claude 订阅模型通道、Langfuse 观测、MCP 服务器、容器沙箱终端后端、3D 建模与逆向工程工具等。插件经 Hermes 插件目录按 reviewed commit 钉定安装，通过 `hermes plugins install/update` 命令管理。核心 agent 循环与工具运行时留在主程序，插件按需安装、独立发版，分 official 与 community 两级。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 插件目录按 reviewed commit 钉定，更新需通过新的审查钉定
- 提供消息平台网关（微信/QQ/X Chat/Discord 等）与 Home Assistant 自动化插件
- Claude Subscription DirectSDK 插件用 Claude Pro/Max 订阅驱动 Hermes 回合，无需单独 API key
- 提供 Singularity/Bubblewrap 沙箱终端后端与 `hermes import-agent` 一键导入其他 agent 配置

## 适用场景

- 让 Hermes Agent 控制智能家居设备并以通知回复
- 在微信、QQ、X 私信中与自己的 agent 对话
- 把会话轨迹接入 Langfuse 做用量与成本观测
- 将 Claude Code/Cursor 等现有 agent 配置迁移到 Hermes

## 场景标签

`LLM 可观测性` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5:  The official plugins for Hermes Agent, built and maintained by Nous Research.
> L6:  One repo, every first-party plugin, installed in one line from the Hermes plugin catalog.
> L34: The **Hermes plugin catalog** is the reviewed index of everything you can install: model providers, memory provider

## 星数曲线

```mermaid
xychart-beta
    title "NousResearch/hermes-official-plugins 星数(近 26 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 606 --> 899
    line [630, 650, 657, 668, 686, 718, 736, 751, 763, 768, 775, 779, 786, 790, 795, 813, 819, 824, 830, 836, 846, 850, 860, 869, 875, 875]
```

2026-11-08 630 → 2026-12-08 875（+245）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6e568be0e4b3` · [字段定义](../../DATASET.md)*
