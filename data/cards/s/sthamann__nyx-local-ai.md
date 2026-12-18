# sthamann/nyx-local-ai

⭐ 109 · TypeScript · MIT · 推送 2026-11-19 · [GitHub](https://github.com/sthamann/nyx-local-ai) · 个人维护

**面向 VS Code/Cursor 的本地优先 AI 编码 Agent 侧边栏面板**

以 VS Code/Cursor 扩展形式运行的本地优先编码 Agent：提供文件编辑 diff 卡片、检查点、审批、@-mentions、语义代码搜索、MCP 工具、任务队列与项目记忆等 Agent 面板功能，所有推理请求发往用户自己的机器（Ollama、LM Studio、llama.cpp、vLLM 等 OpenAI 兼容端点），通过 machine manager 做多主机模型发现、能力探测与自动故障转移。完全离线可用，无账号、无遥测；可选网络使用仅限网页抓取、OCR 语言数据与视觉/嵌入模型下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- machine manager 管理多台推理主机，支持每主机模型发现、能力探测（tools/vision/thinking）与自动故障转移
- 针对本地小模型的容错工程：工具调用恢复、JSON 修复、空白容忍的 edit_file 匹配
- 完全本地化的嵌入索引语义代码搜索（nomic-embed-text，int8 量化）
- 本地 FIM 模型驱动的 Tab 自动补全与模型评测 harness

## 适用场景

- 在无网络/内网环境下进行 AI 辅助编码，代码不出本机
- 管理多台本地推理硬件并让 Agent 在其间自动切换
- 用本地开源模型获得 diff 审批、检查点等 Agent 面板工作流
- 夜间批量排队执行多步编码任务并生成会话报告

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L18: Nyx is that panel. A local-first coding agent in its own editor sidebar that
> L21: but every request goes to **your** machines. No account, no cloud, no telemetry,
> L66: 1. **Built for your own hardware fleet.** A first-class *machine manager* for multiple LAN endpoints (a DGX cluster

## 星数曲线

```mermaid
xychart-beta
    title "sthamann/nyx-local-ai 星数(近 6 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-12-09", "2026-12-17", "2026-12-18"]
    y-axis "stars" 108 --> 117
    line [116, 110, 109, 110, 109, 109]
```

2026-11-19 116 → 2026-12-18 109（-7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `bfbd647f6b30` · [字段定义](../../DATASET.md)*
