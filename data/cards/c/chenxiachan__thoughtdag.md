# chenxiachan/thoughtdag

⭐ 866 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/chenxiachan/thoughtdag) · [官网](https://chenxiachan.github.io/thoughtdag/) · 个人维护 · 中文 README

**给 LLM 用户的无限画布：对话长成可编辑的思维图**

桌面/插件/CLI 三种形态的开源 AI 画布：每次对话交换成为节点，连线决定哪些对话路径进入下一轮的模型上下文，可断开路径、预览请求后发送。支持从答案段落、PDF、图片或网页发起提问并裁剪为独立节点；可打开本地 Claude Code、Codex、DeepSeek Harness 与 Pi 的会话并转为图；提供 recall 召回历史讨论。画布、文档与历史索引留在本地，远程模型调用发送相关内容到所配置的 provider。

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

- 连线即上下文：编辑/断开连线即改变发给模型的输入，发送前可预览请求
- 从答案、PDF、图片或网页发起提问并裁剪为带来源的节点
- 打开本地 Claude Code/Codex/DeepSeek Harness/Pi 会话并转为图，recall 召回历史讨论
- 附公开方法/数据/脚本的研究报告（token 去向、上下文修复）

## 适用场景

- 在同一次探索中保留多条提问线索并自选延续哪些
- 发现模型上下文被污染时，通过删边修复后续回答
- 把此前的 agent 会话转为图继续工作

## 场景标签

`知识图谱` `知识库管理` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L5: **An open-source AI canvas that makes model context visible, editable and testable.**
> L49: > **Wires are the context.** Connect conversation paths to use them in the next question. Disconnect a path without
> L64: Canvases, documents and the history index stay on your machine. Remote model calls send the relevant content to the

## 星数曲线

```mermaid
xychart-beta
    title "chenxiachan/thoughtdag 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 800 --> 872
    line [806, 807, 809, 814, 816, 819, 821, 822, 826, 828, 831, 834, 837, 839, 840, 841, 844, 848, 850, 852, 854, 855, 858, 863, 865, 866]
```

2026-11-25 806 → 2026-12-24 866（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `151fbc07a3b9` · [字段定义](../../DATASET.md)*
