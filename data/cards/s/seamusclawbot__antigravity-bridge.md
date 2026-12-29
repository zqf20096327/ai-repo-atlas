# seamusclawbot/antigravity-bridge

⭐ 6 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/seamusclawbot/antigravity-bridge) · [官网](https://www.youtube.com/playlist?list=PLJzVZZT1DsoQ) · 个人维护

**把 Google Antigravity 接入 NEAR AI、本地模型与多家服务商的桥接工具**

零依赖的 Python 桥接工具，将 Google Antigravity CLI、IDE 与桌面应用连接到 NEAR AI Cloud（含 TEE 模型）、本地/局域网 OpenAI 兼容服务器、云预设与 Colab GPU。核心机制：通过配置文件与快照分离管理模型意图、同步 token 预算、运行本地回环代理，并生成 bin/ 启动器；提供 Two-Layer DLP、TEE 证明预检、多模型评审、MCP 对外暴露与用量账本。要求 Python 3.10+，信任边界声明其不独立证明远端 TEE 执行。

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

- profiles 意图与目录快照分离，自动同步 token 预算并生成 bin/ 启动器
- Two-Layer DLP 与 keyless TEE 证明预检，private 模式默认 fail-closed
- 多模型 council/diff-review 评审与跨端用量/节省账本
- 通过 stdio MCP 向 Codex、Claude Code 等外部 IDE 暴露预检、过滤与评审工具

## 适用场景

- 在 Antigravity 工作流中切换云、本地或专项模型以应对额度与故障
- 在发送 token 前检查 TEE 证明并对敏感代码执行 DLP 过滤
- 用本地/局域网模型处理日常任务并记录花费与节省
- 把评审与隐私过滤工具通过 MCP 接入 Codex CLI、Cursor 等其他环境

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Bridge **Google Antigravity CLI (`agy`)**, **Antigravity IDE**, and **Antigravity Desktop App** with **NEAR AI Cloud
> L33: Antigravity Bridge lets you use cloud, local, and specialist AI models together inside your existing Google Antigra
> L82: `nearai_agy.py` solves all three automatically — separating **intent** (`profiles/*.json`) from **snapshot**, synci

## 星数曲线

```mermaid
xychart-beta
    title "seamusclawbot/antigravity-bridge 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-23 3 → 2026-12-29 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `298c17c574da` · [字段定义](../../DATASET.md)*
