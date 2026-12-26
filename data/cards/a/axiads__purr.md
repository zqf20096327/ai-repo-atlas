# axiads/purr

⭐ 8 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/axiads/purr) · [官网](https://purr.axiads.com) · 组织维护

**本地优先的桌面 AI agent：聊天、文档与代码，本地运行**

面向桌面端的本地优先 AI agent，Electron 应用，支持 Linux/Windows/macOS。功能覆盖流式聊天、本地解析文档（PDF/DOCX/XLSX 等）、带文件/编辑/shell/plan/web 工具的编码 agent（破坏性操作需确认、可撤销）、侧边 canvas 实时预览与跨会话记忆。设置向导读取 GPU 与内存并推荐引擎与模型，启动参数按硬件调优。可连接云 API 但需自备 key，无账号无遥测。限制：无 ARM Linux 构建，更新需签名校验。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设置向导读取 GPU/内存推荐引擎与模型，自动下载并连接
- 编码 agent：文件/编辑/shell/plan/web 工具，每步可审批可撤销
- 针对 7B–35B 小模型设计：单步 JSON 动作、JSON 修复、紧凑提示与自动上下文管理
- 零运行时第三方依赖，package.json 无 dependencies

## 适用场景

- 在本地机器上跑 7B–35B 小模型处理文档与代码项目
- 让 agent 修改代码项目并在 canvas 里实时预览结果
- 用自己的 key 接入 OpenAI/Anthropic/DeepSeek 等云 API 做桌面聊天

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L34: purr is a local-first AI agent for your desktop. Chat with a model, hand it your documents, let it
> L42: - **Coding agent**: one agent with file, edit, shell, plan and web tools, working inside the folder
> L47: - **Local engines**: purr works with Ollama, llama.cpp, LM Studio, vLLM, Strata and Basalt, plus

## 星数曲线

```mermaid
xychart-beta
    title "axiads/purr 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 9
    line [4, 5, 7, 8, 8]
```

2026-12-18 4 → 2026-12-26 8（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e75076b7f367` · [字段定义](../../DATASET.md)*
