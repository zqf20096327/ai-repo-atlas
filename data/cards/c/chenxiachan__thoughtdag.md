# chenxiachan/thoughtdag

⭐ 826 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/chenxiachan/thoughtdag) · [官网](https://chenxiachan.github.io/thoughtdag/) · 个人维护 · 中文 README

**把 LLM 对话组织为可编辑上下文图的无限画布应用**

桌面/插件形式的 AI 画布工具：每次对话交换成为节点，连线决定哪些对话路径进入下一轮模型上下文，可在发送前预览请求内容；支持从答案、PDF、图片或网页的段落分支提问。可打开本地 Claude Code、Codex、DeepSeek Harness、Pi 会话为图，recall 机制将相关历史讨论引入问题。数据本地保存，远程模型调用按配置的 provider 计费，也支持本地端点。研究部分公开了上下文测量的方法与数据。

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

- 连线即上下文：连接/断开对话路径决定模型下一轮读取的内容
- 可从答案、PDF、图片或网页片段分支提问并保留来源
- 打开本地 Claude Code/Codex/DeepSeek Harness/Pi 会话为图，含 recall 与可选 Jev 排序层
- 提供桌面应用、DeepSeek Harness 插件、CLI 与只读 MCP 四种使用方式

## 适用场景

- 在同一画布上并行推进多条问题线索并控制各线索是否延续
- 从长文档/网页片段发起提问而不打断主对话
- 把历史 agent 会话可视化为图并复用其中的讨论
- 检查并编辑每次请求实际使用的来源材料

## 场景标签

`知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **An open-source AI canvas that makes model context visible, editable and testable.**
> L7: Each exchange becomes a node. **Wires are the context.**
> L22: - **Edit the context.** Wires decide which conversation paths reach the next question. Disconnect a path and its no

## 星数曲线

```mermaid
xychart-beta
    title "chenxiachan/thoughtdag 星数(近 23 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 680 --> 839
    line [726, 693, 752, 765, 775, 777, 781, 785, 789, 793, 797, 798, 800, 802, 806, 807, 809, 814, 816, 819, 821, 822, 826]
```

2026-11-02 726 → 2026-12-05 826（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `6589ae545276` · [字段定义](../../DATASET.md)*
