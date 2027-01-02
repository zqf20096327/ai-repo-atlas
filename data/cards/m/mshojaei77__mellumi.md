# mshojaei77/mellumi

⭐ 144 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mshojaei77/mellumi) · 个人维护

**本地优先的个人 AI 伴侣：可配置模型、MCP 工具与本地工作区**

基于 Python 引擎 ReActMCP 与 Windows 优先的 Tauri 桌面界面，将语言模型、MCP 工具调用、研究、个人上下文与定时任务整合到一个开源工作区。工具调用带确定性策略检查、审批门、有界执行与脱敏痕迹；本地 SQLite 存储对话与可检索记忆。开发预览阶段：无公开安装包，桌面完整流程未验证，语音与计算机使用尚未实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 可配置本地或托管 OpenAI 兼容推理，包括 Ollama、vLLM 与 OpenRouter
- MCP 工具调用含策略检查、审批门与有界执行
- SQLite 对话存储与 FTS5 记忆检索，支持导出与删除
- 持久化任务状态、租约与安全恢复的定时任务服务

## 适用场景

- 在本地运行一个可审计工具调用的个人 AI 助手
- 通过 MCP 工具做带引用来源的研究任务
- 管理持久的个人上下文与定时工作流

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: Mellumi is a local-first personal AI companion built to help people turn questions and goals into useful work they 
> L14: The project pairs a Windows-first desktop interface with the existing **ReActMCP** Python agent engine. Run compati

## 星数曲线

```mermaid
xychart-beta
    title "mshojaei77/mellumi 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 143 --> 145
    line [144, 144]
```

2027-01-01 144 → 2027-01-02 144（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `c9dd9bda566f` · [字段定义](../../DATASET.md)*
