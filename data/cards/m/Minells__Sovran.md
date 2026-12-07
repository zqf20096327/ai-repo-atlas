# Minells/Sovran

⭐ 3 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Minells/Sovran) · [官网](https://minells.github.io/Sovran-Website) · 个人维护

**连接自建模型服务器的 VS Code 开源编程 Agent**

VS Code 扩展形式的 AI 编程 Agent，面向已自建模型服务器的开发者：本地 Ollama、GPU 服务器 vLLM、LM Studio、LiteLLM 网关或任意 OpenAI 兼容端点均可接入，无官方后端、无账号、无遥测。Agent 可读写文件、运行经批准的命令、执行 Git 操作，所有编辑以原生 diff 呈现并可一键撤销；提供 Plan/Act 双模式、三级审批、工具按需加载与上下文压缩、MCP 集成目录。以 VSIX 分发（公测预发布，Marketplace 未上架），需 VS Code 1.95+，效果取决于所接模型的上下文窗口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 连接 Ollama/LM Studio/vLLM/LiteLLM 及任意 OpenAI 兼容端点
- Plan 只读/Act 编辑双模式与三级审批（Ask/Auto-edit/Auto）
- 每次编辑保存检查点，可一键撤销 Agent 改动
- 支持 MCP 集成（stdio/Streamable HTTP），可从 Claude Desktop、Cursor、Cline、VS Code 导入配置

## 适用场景

- 在内网/公司网关环境下使用接自有模型的编程助手
- 用本地 Ollama 模型在 VS Code 内做代码解释、审查与修改
- 通过 MCP 连接 GitHub/GitLab、Playwright、监控类工具扩展 Agent 能力

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  The open-source AI coding agent for VS Code that runs on your models.
> L30: Most AI coding assistants assume a cloud model and a vendor account. Sovran assumes the opposite: **you already run
> L51: │  VS Code ─▶ Sovran ─▶ files, terminal,   │   HTTPS    │  Ollama · LM Studio · vLLM │

## 星数曲线

```mermaid
xychart-beta
    title "Minells/Sovran 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6cb12821fcd4` · [字段定义](../../DATASET.md)*
