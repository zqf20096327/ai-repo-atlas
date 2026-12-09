# aic0d3r/local-ai-harness

⭐ 40 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/aic0d3r/local-ai-harness) · [官网](https://aic0d3r.github.io/local-ai-harness/) · 个人维护

**为本地 GPU 安装并调优 LLM 引擎、自动接入编码 Agent 的工具**

面向本地 LLM 用户的硬件适配工具：探测硬件与实时 prefill/decode 速度后，安装并启动所选引擎，按引擎和模型自动调整 pi 编码代理的上下文、输出上限、采样等配置。支持十一种本地引擎切换与云混合模型，引擎升级自带测试与失败回滚，附带 token 削减、语义搜索、taint-gate 审批等扩展。Linux 支持完整向导，Windows 处于 beta，macOS 仅支持连接已有引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令切换引擎/模型并自动重调代理配置
- 升级自测，失败或减速超 5% 时自动/手动回滚
- 通过本地桥接连接 Claude Code、Codex CLI、OpenCode、Aider
- tool-trim、语义搜索、sidecar 等 token 削减机制

## 适用场景

- 在 Strix Halo 等硬件上快速搭建本地编码代理环境
- 在多个本地引擎之间切换而无需手动改配置
- 让 Claude Code/Codex CLI 等代理使用本地模型

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L52: Run `./harness use <engine>` or `./harness config` to swap among eleven local engines (CIRU, halogen, osmos, Strata
> L60: Use pi directly, drive Claude Code, Codex CLI, OpenCode, or Aider over `./harness serve`, or connect from desktop a
> L117: |Linux|Verified|`./harness setup` installs, starts, upgrades, and rolls back engines|

## 星数曲线

```mermaid
xychart-beta
    title "aic0d3r/local-ai-harness 星数(近 4 点)"
    x-axis ["2026-11-10", "2026-11-29", "2026-12-02", "2026-12-09"]
    y-axis "stars" 37 --> 41
    line [38, 39, 40, 40]
```

2026-11-10 38 → 2026-12-09 40（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5b79e96b9cf9` · [字段定义](../../DATASET.md)*
