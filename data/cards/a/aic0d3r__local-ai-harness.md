# aic0d3r/local-ai-harness

⭐ 48 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/aic0d3r/local-ai-harness) · [官网](https://aic0d3r.github.io/local-ai-harness/) · 个人维护

**为 GPU 自动装好本地 LLM 引擎并调优编码 Agent 的工具**

本地 LLM 引擎与编码 Agent 的一体化配置工具：安装脚本探测硬件与实测 prefill/decode 速度，为所选引擎自动配置 Agent 的上下文、输出上限、采样与视觉参数；支持十一种本地引擎的一键切换，升级时自测并在失败或减速超 5% 时回滚。附带 token 节省栈（工具裁剪、语义搜索、sidecar 摘要）、taint-gate 风险命令确认，以及为 Claude Code/Codex CLI 等客户端提供协议桥接。Linux 主路径完整，Windows 为 beta，macOS 仅支持连接已有引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 一条命令切换引擎/模型并按后端重新调优 Agent 参数
- 引擎升级自测，失败或减速超 5% 自动回滚
- tool-trim/semble/serena 等 token 节省栈与可选 sidecar 摘要
- 本地桥接服务 Anthropic Messages 与 Responses API，接入多种编码 Agent

## 适用场景

- 在 Strix Halo 或 NVIDIA/AMD 显卡上跑本地模型写代码
- 让 Claude Code、Codex CLI、Aider 等接入本地引擎
- 频繁换模型时免去手工重配 Agent 参数
- 离线/隐私场景下控制哪些数据出网

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Engine updates break local setups, and swapping models forces you to retune your agent by hand. This local AI stack
> L52: Run `./harness use <engine>` or `./harness config` to swap among eleven local engines (CIRU, halogen, osmos, Strata
> L33: solves the engine and agent layers together.

## 星数曲线

```mermaid
xychart-beta
    title "aic0d3r/local-ai-harness 星数(近 7 点)"
    x-axis ["2026-11-19", "2026-11-29", "2026-12-02", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-18"]
    y-axis "stars" 37 --> 49
    line [38, 39, 40, 43, 44, 46, 48]
```

2026-11-19 38 → 2026-12-18 48（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `bdba7618210a` · [字段定义](../../DATASET.md)*
