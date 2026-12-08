# Continuum-AI-Corp/OrcaRouter-Lite

⭐ 4,144 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) · [官网](https://www.orcarouter.ai) · 组织维护 · 中文 README

**给开发者和团队自托管的 LLM 路由网关：按 agent 计费与预算控制**

OrcaRouter 的开源版本，以 OpenAI/Anthropic/Gemini 兼容 API 的形式在本地或自有服务器上运行，为 Claude Code、Codex、Gemini CLI 等编码 agent 提供统一入口。核心机制：每个 agent 分配独立密钥以分项统计花费、每日预算与 80%/100% 通知、model="auto" 按能力要求选最便宜模型、故障时降级到其他 provider 或托管 OrcaRouter。桌面版为菜单栏应用，携带本地 SQLite，也可用 uvx/Docker 运行服务端。组织级功能（SSO/SCIM、全组织预算）位于付费托管版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 兼容 OpenAI/Anthropic/Gemini 三种协议的统一路由入口，支持流式 SSE
- 每个 agent 独立密钥，按 agent 分项统计花费与每日预算告警/暂停
- model="auto" 按能力需求自动选择配置内最便宜模型，并回传 x-orca-resolved-model
- 启动时从 LiteLLM 社区定价数据库加载 100+ 模型目录

## 适用场景

- 把多个编码 agent 的模型调用收敛到一个自托管网关
- 按 agent 设每日预算并超出时暂停调用
- 本地 provider 密钥缺模型或故障时接入托管上游兜底

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L58: OrcaRouter Lite is the open-source edition of OrcaRouter. It runs on your computer or your server, speaks the OpenA
> L211: Send `model="auto"` and OrcaRouter picks the **cheapest** model in your configured providers that meets the reques
> L143: |**OrcaRouter Lite**|One developer up to a team that wants spend per agent, budgets and failover without new infra

## 星数曲线

```mermaid
xychart-beta
    title "Continuum-AI-Corp/OrcaRouter-Lite 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1612 --> 4210
    line [1828, 1976, 2054, 2343, 2645, 2698, 2899, 3146, 3301, 3419, 3479, 3383, 2999, 3057, 3060, 3191, 3271, 3356, 3437, 3479, 3492, 3516, 3892, 3917, 3927, 3994, 3994]
```

2026-11-08 1,828 → 2026-12-08 3,994（+2,166）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `54ffef595fe0` · [字段定义](../../DATASET.md)*
