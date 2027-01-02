# aaen-studios/loom

⭐ 13 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/aaen-studios/loom) · [官网](https://loom.rip) · 组织维护

**自托管应用：在电脑与手机上与自己的 AI agents 对话**

自托管的 agent 聊天应用：agents 通过 ACP（Agent Client Protocol）运行在 Claude Code、Codex 等 agent 程序上，回答以图表、表单、仪表盘等视图呈现在聊天中（用自研 Weft 语言编写）。提供权限模式与规则、按名使用密钥、沙箱容器与浏览器、记忆/技能/定时例程等功能。覆盖 Windows/macOS/Linux 桌面、iPhone（TestFlight beta）、Linux 服务器脚本与 Docker 部署，MIT 许可，代码为 Rust/GPUI 与 Swift。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 ACP 接入 Claude Code、Codex、Gemini CLI、goose 等多种 agent 程序
- 聊天内原生渲染图表/表单/仪表盘等视图（Weft UI 语言）
- 权限模式加规则覆盖，动作记入活动日志，密钥按名调用且对回读隐藏
- 支持桌面、iPhone、服务器脚本、Docker 多种部署方式

## 适用场景

- 在自己电脑或服务器上托管个人 AI agents 并跨设备访问
- 让 agents 产出带图表和表单的交互式结果而非纯文本
- 在沙箱容器中让 agent 安全操作并随时接管其浏览器

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: loom is an app for your own AI agents. Ask them for something and they make the actual thing, instead of a wall of t
> L12: - **Your own agent programs.** Each agent runs on an agent program, through the Agent Client Protocol: Claude Code,
> L17: - **Self-hosted and MIT licensed.** On your computer with no server, on a Linux server, or in Docker. Everything is

## 星数曲线

```mermaid
xychart-beta
    title "aaen-studios/loom 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-19", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 9 --> 14
    line [10, 11, 12, 13, 13]
```

2026-12-14 10 → 2027-01-02 13（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `7cd542a50f1a` · [字段定义](../../DATASET.md)*
