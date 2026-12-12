# bytedance/deer-flow

⭐ 86,361 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/bytedance/deer-flow) · [官网](https://deerflow.tech) · 组织维护 · 中文 README

**为开发者编排子代理、记忆与沙箱的长时程 SuperAgent 运行框架**

DeerFlow 是字节跳动开源的 SuperAgent 运行框架（harness），从 Deep Research 框架重写为基于 LangGraph/LangChain 的代理基础设施：内置文件系统、长期记忆、技能系统、沙箱执行，可规划并派生子代理处理分钟到小时级的任务。提供 Web UI（localhost:2026）、TUI 终端、API 与 Python 客户端，支持 MCP 服务器、IM 渠道接入、定时任务与 LangSmith/Langfuse 追踪。模型无关，走 OpenAI 兼容 API；本地运行需 Node.js 22+/pnpm/uv/nginx，官方推荐 Docker 部署。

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

- 编排子代理、记忆、技能与沙箱执行的长时程任务框架
- 基于 LangGraph 与 LangChain 构建，模型无关（OpenAI 兼容 API）
- 提供 Docker 与本地开发两种运行方式，make setup 交互式配置
- 支持 MCP 服务器、IM 渠道（飞书/Slack/Telegram 等）与 RAGFlow 私有知识检索

## 适用场景

- 搭建能自主执行多步研究、写代码、做文档的代理系统
- 通过沙箱让代理安全地执行命令和读写文件
- 把代理接入飞书/Slack/Telegram 等 IM 渠道运行定时任务

## 场景标签

`Agent 框架` `多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L10: DeerFlow (**D**eep **E**xploration and **E**fficient **R**esearch **Flow**) is an open-source **super agent harness
> L100: DeerFlow 2.0 is no longer a framework you wire together. It's a super agent harness — batteries included, fully ex

## 星数曲线

```mermaid
xychart-beta
    title "bytedance/deer-flow 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 85215 --> 86465
    line [85319, 85341, 85370, 85406, 85448, 85494, 85529, 85550, 85582, 85614, 85707, 85804, 85856, 85880, 85902, 85955, 86019, 86062, 86102, 86135, 86166, 86186, 86243, 86327, 86361]
```

2026-11-13 85,319 → 2026-12-12 86,361（+1,042）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `893554bc7501` · [字段定义](../../DATASET.md)*
