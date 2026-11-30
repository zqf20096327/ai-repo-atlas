# chenxiachan/thoughtdag

⭐ 816 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/chenxiachan/thoughtdag) · [官网](https://chenxiachan.github.io/thoughtdag/) · 个人维护 · 中文 README

**无限画布：LLM 对话生长为可编辑的思考图谱**

ThoughtDAG 是一个开源 AI 画布，把每轮对话交换变成节点，通过连线（wires）决定哪些对话路径进入下一轮模型上下文；支持分支侧问、从 PDF/图片/网页段落提问并保留来源、预览请求后再发送。可作为 macOS/Windows/Linux 桌面应用、DeepSeek Harness 插件、CLI 与只读 MCP 运行，可打开本地 Claude Code/Codex 等会话为图谱；附带上下文测量研究报告与方法脚本，本地数据存储在用户机器上。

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

- 连线即上下文：可断开/连接对话路径并预览发给模型的请求
- 从答案段落、PDF、图片、网页提问并裁剪为带来源的节点
- 打开本地 Claude Code、Codex、DeepSeek Harness、Pi 会话为图谱
- 浏览器示例画布无需 API key 即可打开

## 适用场景

- 在同一画布上并行推进多条探究线索并控制各自延续
- 审计并编辑一次提问实际使用的上下文材料
- 以图谱形式回顾和续接此前的 agent 会话记录

## 场景标签

`知识库管理` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L5: **An open-source AI canvas that makes model context visible, editable and testable.**
> L22: - **Edit the context.** Wires decide which conversation paths reach the next question. Disconnect a path and its no
> L64: Canvases, documents and the history index stay on your machine. Remote model calls send the relevant content to the

## 星数曲线

```mermaid
xychart-beta
    title "chenxiachan/thoughtdag 星数(近 23 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 681 --> 828
    line [712, 716, 719, 723, 726, 693, 752, 765, 775, 777, 781, 785, 789, 793, 797, 798, 800, 802, 806, 807, 809, 814, 816]
```

2026-10-28 712 → 2026-11-30 816（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `aa41bc3bef12` · [字段定义](../../DATASET.md)*
