# Audrey-cn/agent-dispatch

⭐ 137 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Audrey-cn/agent-dispatch) · 个人维护 · 中文 README

**本机多模型网关：统一接入多供应商并修复协议兼容**

由桌面端（Electron）与 CLI 组成的本地模型网关，监听本机回环地址。用户配置 OpenAI Chat Completions/Responses、Anthropic Messages、Google Gemini 原生协议的供应商后，客户端统一经由网关接入；网关转换请求、就地修复不兼容的工具参数与回执，提供识图代读、限流备援、联网搜索与生成分流等扩展能力，并在「请求与用量」记录转发与额外调用。提供 macOS/Windows/Linux 安装包及 SHA-256 校验，支持应用内更新与旧版配置迁移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI、Anthropic、Gemini 三类协议接入与请求转换
- 本地修复不兼容的工具参数与回执，缺参时拦截调用
- 识图代读、HTTP 429/503 备援、联网搜索、生图分流等扩展能力
- 请求与用量明细记录，支持结果不明时不自动重发的保守策略

## 适用场景

- 在常用客户端用同一本机入口接入不同模型供应商
- 客户端与某供应商协议不兼容时由网关修复调用
- 为主模型配置识图代读与限流时的备援模型
- 核对每次请求实际经过的上游与额外计费调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **本地 AI 模型网关与协议兼容修复工具** · 下载桌面版 · English · 升级与恢复 · 开发指南
> L36: 1. 在「供应商 → 添加供应商」选择套餐，核对地址和协议后填写密钥。从候选项中选择模型，也可以拉取账户目录或手填模型 ID。候选项不代表账户已有权限。支持 OpenAI Chat Completions、Responses、An

## 星数曲线

```mermaid
xychart-beta
    title "Audrey-cn/agent-dispatch 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 49 --> 103
    line [53, 99]
```

2026-12-18 53 → 2026-12-19 99（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a05c65e50fc1` · [字段定义](../../DATASET.md)*
