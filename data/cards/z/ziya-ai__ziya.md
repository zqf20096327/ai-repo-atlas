# ziya-ai/ziya

⭐ 42 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/ziya-ai/ziya) · [官网](https://github.com/ziya-ai/ziya) · 组织维护

**自托管 AI 工作台：聊天 UI 与编码 agent 一体的本地工具**

本地运行的 Python 工具，将聊天界面与编码 agent 结合：可并行运行多个对话与后台任务并保留各自文件、模型与历史；针对仓库提出变更时输出可点击应用、可撤销的 diff；依赖图、时序图、数学排版等在对话内渲染；支持 PDF/Word/Excel/图片/抓包文件直接进入上下文；线程可持久化、分叉并跨周恢复，模型被告知期间文件变化。通过 pip 安装后运行 ziya 命令打开 localhost:6969，无需账号与遥测，MIT 许可。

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

- 多线程并行与后台任务，各线程保留文件、模型与历史
- 变更以可审阅、可一键应用、可撤销的 diff 呈现
- 支持任意模型并可在会话中途切换（云厂商与本地 Ollama/LM Studio）
- 工具结果带密码学签名，伪造的工具输出被拒绝

## 适用场景

- 同时推进多个项目分支与后台任务而不丢失上下文
- 让 agent 修改仓库代码并通过 diff 审阅应用
- 阅读大型 PDF 或抓包文件并就代码结构提问
- 长会话分叉与摘要素材交接，数周后恢复继续工作

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L1: A self-hosted AI harness for technical work — the chat UI and the coding agent in one local tool.
> L11: - **Point it at a repo and ask for a change.** You get validated diffs to review, apply with a click, and undo if t
> L16: - **Use any model, and switch mid-thread.** Bedrock, Anthropic, OpenAI, Gemini, z.ai, or a local model through Olla

## 星数曲线

```mermaid
xychart-beta
    title "ziya-ai/ziya 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-11-24 42 → 2026-12-23 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `32e82ef050db` · [字段定义](../../DATASET.md)*
