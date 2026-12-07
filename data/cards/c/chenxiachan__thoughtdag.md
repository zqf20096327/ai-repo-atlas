# chenxiachan/thoughtdag

⭐ 831 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/chenxiachan/thoughtdag) · [官网](https://chenxiachan.github.io/thoughtdag/) · 个人维护 · 中文 README

**将 LLM 对话生长为可编辑思维图的无限画布**

ThoughtDAG 把每次模型交互记录为画布节点，用连线（wires）决定哪些对话路径进入下一次请求的上下文：断开路径即可在不删除内容的情况下排除其影响，发送前可预览请求。支持从答案段落、PDF、图像或网页发起分支提问，可打开本地 Claude Code、Codex、DeepSeek Harness 等会话为图，并提供 CLI 与只读 MCP。画布与索引保存在本地，远程模型调用按所配置的 provider 计费，也支持本地 Ollama 与 OpenAI 兼容端点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 节点-连线结构：连线决定下一问的模型上下文，发送前可预览请求
- 从文档/PDF/图像/网页片段分支提问并保留来源
- 打开本地 Claude Code、Codex、DeepSeek Harness、Pi 会话为图，recall 检索相关历史讨论
- 提供桌面应用、DeepSeek Harness 插件、CLI 与只读 MCP 多种形态

## 适用场景

- 在多线索探索中挑选哪些对话路径延续到下一问
- 从 PDF 或网页内容发起追问并把片段固定为独立节点
- 把本地 agent 会话记录可视化为图并编辑上下文
- 本地运行 Ollama 或 OpenAI 兼容端点进行对话探索

## 场景标签

`知识库管理` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L5: **An open-source AI canvas that makes model context visible, editable and testable.**
> L7: Each exchange becomes a node. **Wires are the context.**
> L22: - **Edit the context.** Wires decide which conversation paths reach the next question. Disconnect a path and its no

## 星数曲线

```mermaid
xychart-beta
    title "chenxiachan/thoughtdag 星数(近 24 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 680 --> 844
    line [693, 752, 765, 775, 777, 781, 785, 789, 793, 797, 798, 800, 802, 806, 807, 809, 814, 816, 819, 821, 822, 826, 828, 831]
```

2026-11-07 693 → 2026-12-07 831（+138）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f6994c834f1f` · [字段定义](../../DATASET.md)*
