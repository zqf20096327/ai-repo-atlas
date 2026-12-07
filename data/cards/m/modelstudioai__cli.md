# modelstudioai/cli

⭐ 380 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/modelstudioai/cli) · [官网](https://bailian.console.aliyun.com/cli) · 组织维护 · 中文 README

**阿里云百炼官方 CLI：一条命令调用模型、搜索与工作流**

面向 AI Agent 框架的命令行工具，将百炼平台的模型生成、嵌入与重排、资产理解、应用编排、训练部署、批量推理与账号管理能力暴露为结构化工具调用。支持把百炼 MCP 服务器注册到多个编程 Agent，提供 npm、macOS/Linux、Windows 安装脚本。部分功能（应用编排、MCP 配置、训练部署、账号操作）仅限中国站账号使用。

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

- 全模态生成：文本、图像、视频与语音，含编辑与参考生成
- 将命令暴露为结构化工具调用，供 AI Agent 框架使用
- 原生 MCP 配置：注册百炼 MCP 服务器到多个编程 Agent
- 支持数据集上传、SFT/DPO/CPT 微调与批量推理任务

## 适用场景

- 让 Agent 代为生成图像视频、转录音频等模型调用任务
- 从 CLI 管理知识库、数据集与模型部署实例
- 准备数据并提交微调、蒸馏与强化学习作业
- 查询模型用量、配额与调用监控并创建告警规则

## 场景标签

`图像生成` `视频生成` `微调` `强化学习` · 领域:内容生成

## 证据(README 行号)

> L3: **The official command-line interface for Aliyun Model Studio (DashScope) AI Platform**
> L16: _Built for AI Agents. Every command works as a structured tool call._
> L25: - **Native MCP setup** — Register Bailian MCP servers in Codex, Claude Code, Cursor, Qoder, Qoder Work, QwenWork (千

## 星数曲线

```mermaid
xychart-beta
    title "modelstudioai/cli 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-15", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 362 --> 381
    line [363, 369, 370, 371, 372, 371, 372, 373, 374, 375, 376, 378, 379, 380, 380]
```

2026-11-07 363 → 2026-12-07 380（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `07c1ecd29aa5` · [字段定义](../../DATASET.md)*
