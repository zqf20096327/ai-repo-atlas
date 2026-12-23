# bytedance/deer-flow

⭐ 86,705 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bytedance/deer-flow) · [官网](https://deerflow.tech) · 组织维护 · 中文 README

**编排子代理、记忆与沙箱的开源 SuperAgent 运行时框架**

DeerFlow 是字节跳动开源的 SuperAgent harness，基于 LangGraph 与 LangChain 构建，内置文件系统、记忆、技能、沙箱执行，可规划并派生子代理处理从数分钟到数小时的多步任务。从 1.x 的 Deep Research 框架重写为 2.0 运行时形态；模型无关，兼容 OpenAI API。支持 Docker 或本地运行（Node.js 22+/pnpm/uv/nginx），提供 IM 通道、MCP、定时任务等扩展，并附安全警示：网关管理员权限等同主机代码执行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 2,457 位贡献者
- 涨星:近 1 天 **+72**(自 20261016 起算)
- 安装:npm 包 `@minimax-ai/code` 月下载 57,110
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 基于 LangGraph/LangChain 的子代理编排与任务委派
- 沙箱执行（boxd/veFaaS 等 provider）与长期记忆
- OpenAI 兼容 API 的模型无关接入
- IM 通道（飞书/Slack/Telegram 等）、MCP 服务器与技能系统集成

## 适用场景

- 运行长时间的多步研究与编码自动化任务
- 构建可派生子代理、带沙箱与记忆的 agent 工作流
- 接入 IM 通道与 GitHub webhooks 驱动 agent 响应

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: DeerFlow (**D**eep **E**xploration and **E**fficient **R**esearch **Flow**) is an open-source **super agent harness
> L100: DeerFlow 2.0 is no longer a framework you wire together. It's a super agent harness — batteries included, fully ex
> L140: DeerFlow is model-agnostic — it works with any LLM that implements the OpenAI-compatible API. That said, it perfor

## 星数曲线

```mermaid
xychart-beta
    title "bytedance/deer-flow 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 85505 --> 86814
    line [85614, 85707, 85804, 85856, 85880, 85902, 85955, 86019, 86062, 86102, 86135, 86166, 86186, 86243, 86327, 86361, 86380, 86405, 86425, 86486, 86519, 86576, 86604, 86629, 86649, 86684, 86705]
```

2026-11-24 85,614 → 2026-12-23 86,705（+1,091）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `7b6fa2b9fd10` · [字段定义](../../DATASET.md)*
