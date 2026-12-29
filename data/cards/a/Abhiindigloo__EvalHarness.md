# Abhiindigloo/EvalHarness

⭐ 13 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Abhiindigloo/EvalHarness) · [官网](https://indigloo.co) · 组织维护

**帮开发者找到通过自定测试的最便宜 AI 模型的 MCP 工具**

Model Finder 由五个 Agent Skills 加一个本地 MCP server 组成（Python 3.9+ 标准库，无依赖，无网络调用、无 API key）。工作流覆盖：审计仓库中的模型 ID、从提示文件起草测试用例（默认剥离个人数据）、用用户自己的 key 运行评测并测量通过率/延迟/成本、按每通过答案成本排序、生成 cheapest-first 路由与 LiteLLM 配置、以及为退役模型规划迁移。提供 11 个只读 MCP 工具，支持 Claude Code、Codex CLI、Copilot CLI、Gemini CLI、Cursor 等客户端接入；本体验评性质，不改动用户在用的模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个 Agent Skills：find-model / eval-models / route-models / size-local-model / migrate-model
- 11 个只读 MCP 工具，覆盖审计、评测配置校验、证据报告与路由生成
- 本地 stdio MCP server，标准库实现，无依赖、无网络调用
- eligibility 规则输出 eligible/ineligible/unknown，缺失证据不通过

## 适用场景

- 在多个候选模型中找出满足质量门槛的最便宜选项
- 评测仓库现用模型并为退役模型挑选继任者
- 生成带质量防护的 cheapest-first 路由与 LiteLLM 配置
- 估算本地模型权重与 KV cache 内存并对比自有硬件

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L14:  Find the cheapest AI model that passes your own tests, and keep it that way.
> L29: > **Runs locally.** Model Finder is a set of five Agent Skills plus a local MCP server (`mcp/server.py`, Python 3.9
> L84: |`route-models`|Builds a cheapest-first routing setup: a standalone router with quality guards plus a LiteLLM confi

## 星数曲线

```mermaid
xychart-beta
    title "Abhiindigloo/EvalHarness 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-12-07", "2026-12-12", "2026-12-23", "2026-12-29"]
    y-axis "stars" 6 --> 14
    line [7, 11, 12, 13, 13]
```

2026-11-22 7 → 2026-12-29 13（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `828f840bbf48` · [字段定义](../../DATASET.md)*
