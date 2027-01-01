# ziya-ai/ziya

⭐ 42 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ziya-ai/ziya) · [官网](https://github.com/ziya-ai/ziya) · 组织维护

**自托管的本地 AI 技术工作台：聊天 UI 与编码 agent 合一**

以本地工具形式运行的 AI 工作台，将浏览器聊天界面与可直接改代码的 agent 结合：读取磁盘上的项目、以 diff 形式给出可一键应用与撤销的变更、运行 shell 工具、内联渲染图表与公式。支持多线程并行与后台任务通知，会话持久化、可分叉并在长期后恢复，文件变更被跟踪并告知模型。面向开发者与工程师，覆盖开发、架构分析与运维调查等场景；pip 安装，MIT 许可，无账号与遥测，模型经 Bedrock/Anthropic/OpenAI/Gemini/z.ai 或本地 Ollama 接入。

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

- 多会话并行与后台任务，线程持久、可分叉、可数周后恢复
- 输出经验证的 diff，一键应用与撤销；工具结果签名防伪造
- PDF/Office/压缩包/抓包文件等直接入上下文，支持万页级 PDF
- 线程中途切换模型，并按端点与模型家族逐请求组装提示词

## 适用场景

- 并行推进迁移、生产调查与设计文档等多项任务
- 让 agent 对仓库提出代码变更并以 diff 审核
- 阅读大型 PDF、抓包文件等材料并就代码提问
- 长时间（上百轮）会话中保持任务上下文不丢失

## 场景标签

`编码 Agent` `代码审查` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L1: A self-hosted AI harness for technical work — the chat UI and the coding agent in one local tool.
> L16: - **Use any model, and switch mid-thread.** Bedrock, Anthropic, OpenAI, Gemini, z.ai, or a local model through Olla
> L25: **Ziya is both halves in one local tool.** It reads your project straight from disk, proposes changes as diffs you 

## 星数曲线

```mermaid
xychart-beta
    title "ziya-ai/ziya 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-12-03 42 → 2027-01-01 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `25f87347dfc7` · [字段定义](../../DATASET.md)*
