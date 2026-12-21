# Audrey-cn/agent-dispatch

⭐ 158 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Audrey-cn/agent-dispatch) · 个人维护 · 中文 README

**本地多模型网关，给客户端统一接入多供应商模型**

提供 Mirage 桌面端与 CLI 两种形态的本地 AI 模型网关：在常用客户端里以同一本机入口接入 OpenAI、Anthropic、Gemini 协议的供应商，转换请求并就地修复不兼容参数与工具回执，支持模型兜底、识图代读、联网搜索与生成分流等扩展能力。按调用 ID 匹配工具回执以支持断线后任务恢复，网关监听本机回环地址，在「请求与用量」记录实际转发与额外调用。桌面版提供各平台安装包，也可从源码构建。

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

- 支持 OpenAI Chat Completions、Responses、Anthropic Messages 与 Google Gemini 原生接口
- 本地修复工具参数并按调用 ID 匹配回执，断线后可继续任务
- 单模型兜底：识图代读与 429/503 故障备援
- 提供 macOS/Windows/Linux 安装包与源码构建

## 适用场景

- 用一个本机网关给不同客户端接入多家模型供应商
- 客户端与上游协议不兼容时自动修复参数与工具回执
- 主模型限流或拒收图片时切换到备援或代读模型

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: **本地 AI 模型网关与协议兼容修复工具** · 下载桌面版 · English · 升级与恢复 · 开发指南
> L5: 在常用客户端里选择模型，用同一个本机入口接入不同供应商。Dispatch 转换请求、修复不兼容的参数与工具回执，并在「请求与用量」中记录实际发生的转发、辅助调用及备援。
> L34: 1. 在「供应商 → 添加供应商」选择套餐，核对地址和协议后填写密钥。从候选项中选择模型，也可以拉取账户目录或手填模型 ID。候选项不代表账户已有权限。支持 OpenAI Chat Completions、Responses、An

## 星数曲线

```mermaid
xychart-beta
    title "Audrey-cn/agent-dispatch 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 43 --> 168
    line [53, 99, 137, 158]
```

2026-12-18 53 → 2026-12-21 158（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `08aff9db8549` · [字段定义](../../DATASET.md)*
