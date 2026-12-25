# modelstudioai/cli

⭐ 393 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/modelstudioai/cli) · [官网](https://bailian.console.aliyun.com/cli) · 组织维护 · 中文 README

**给 AI Agent 接入阿里云百炼模型与工作流能力的官方 CLI**

阿里云百炼（DashScope）官方命令行工具，将文本/图像/视频/语音生成、embedding 与 rerank、资产理解、托管 Agent 与工作流调用、知识库检索、联网搜索、批量推理、模型微调与部署等平台能力封装为结构化命令，供 AI Agent 框架以工具调用方式使用。支持在 Codex、Claude Code、Cursor 等客户端一键注册 MCP 服务器。安装需 Node.js ≥18.17（npm 路径）或使用平台安装脚本；部分功能仅限中国站账号。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将模型生成、embedding/rerank、语音识别等能力封装为结构化命令调用
- 原生 MCP 设置：可在 Claude Code、Cursor、Gemini CLI 等客户端注册百炼 MCP 服务器
- 覆盖训练部署（SFT/DPO/CPT、强化学习沙箱、OPD 蒸馏）与批量推理任务
- 账号、用量计费、免费额度与配额管理命令

## 适用场景

- 让 coding agent 通过工具调用生成图像/视频或转写语音
- 从命令行管理百炼上的 Agent、工作流与知识库
- 查询模型用量、账单与免费额度并设置告警规则
- 准备数据集并提交微调与模型评估任务

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **The official command-line interface for Aliyun Model Studio (DashScope) AI Platform**
> L16: _Built for AI Agents. Every command works as a structured tool call._
> L25: - **Native MCP setup** — Register Bailian MCP servers in Codex, Claude Code, Cursor, Qoder, Qoder Work, QwenWork (千

## 星数曲线

```mermaid
xychart-beta
    title "modelstudioai/cli 星数(近 13 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 373 --> 394
    line [374, 375, 376, 378, 379, 380, 383, 385, 387, 389, 391, 393, 393]
```

2026-11-26 374 → 2026-12-25 393（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `cc776e95e0ca` · [字段定义](../../DATASET.md)*
