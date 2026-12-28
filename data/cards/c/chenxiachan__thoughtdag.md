# chenxiachan/thoughtdag

⭐ 873 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/chenxiachan/thoughtdag) · [官网](https://chenxiachan.github.io/thoughtdag/) · 个人维护 · 中文 README

**把 LLM 对话长成可编辑思维图谱的无限画布**

AI 画布应用：每轮对话成为节点，连线（wires）决定哪些对话路径作为上下文进入下一次提问，发送前可预览请求。支持从回答片段、PDF、图片或网页发起分支提问并保留来源，可打开本地 Claude Code、Codex、DeepSeek Harness 与 Pi 会话为图谱，Recall 可召回相关历史讨论。分发形式包括桌面应用（macOS/Windows/Linux）、DeepSeek Harness 插件、CLI 与只读 MCP；画布与历史索引保存在本机，模型调用可配置远程提供商或本地端点。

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

- 连线即上下文：断开路径即从请求中移除，节点保留在画布
- 从回答片段、PDF、图片或网页发起分支提问并保留来源
- 打开本地 Claude Code/Codex/DeepSeek Harness 会话为图谱
- 提供桌面应用、DeepSeek Harness 插件、CLI 与只读 MCP

## 适用场景

- 并行推进多条探究线索并选择哪些延续到下一次提问
- 从文档或 PDF 的片段直接分支提问
- 以图谱形式回顾过去的 agent 会话
- 检查并编辑每次请求实际使用的上下文材料

## 场景标签

`知识库管理` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L5: **An open-source AI canvas that makes model context visible, editable and testable.**
> L22: - **Edit the context.** Wires decide which conversation paths reach the next question. Disconnect a path and its no
> L30: |Desktop app (macOS, Windows, Linux)|`brew install --cask thoughtdag`, or download|

## 星数曲线

```mermaid
xychart-beta
    title "chenxiachan/thoughtdag 星数(近 26 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 809 --> 878
    line [814, 816, 819, 821, 822, 826, 828, 831, 834, 837, 839, 840, 841, 844, 848, 850, 852, 854, 855, 858, 863, 865, 866, 867, 869, 873]
```

2026-11-29 814 → 2026-12-28 873（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `924083dc0c95` · [字段定义](../../DATASET.md)*
