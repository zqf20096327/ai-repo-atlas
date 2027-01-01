# Janiecc/chat-memory-refinery

⭐ 28 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/Janiecc/chat-memory-refinery) · 个人维护 · 中文 README

**把 ChatGPT 聊天导出提炼为可审计长期记忆候选的离线工具**

隐私优先、离线优先的参考工具包：解析 ChatGPT 官方 JSON/ZIP 导出的有效对话分支，经两段式 Agent 流水线（可选 Router/Classifier 粗筛 + Extractor 提取）产出带原文证据引用、稳定 ID 与审核状态的结构化长期记忆候选。所有候选强制标记 tentative/pending-review，不自动写入长期记忆。默认离线 mock 提取器，不发起网络请求；Extractor 与 Sink（默认 JSONL）均为可替换接口。仅支持 ChatGPT 导出，Claude 等平台与 Router 层为预留扩展点、未内置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解析 ChatGPT 官方 JSON/ZIP 导出的有效对话分支
- 候选强制携带 evidence_quote、来源引用与 tentative/pending-review 状态
- Extractor 与 Sink 提供可替换接口，默认离线 JSONL Sink
- ZIP 解析含条目数、大小、压缩比等 fail-closed 安全边界

## 适用场景

- 把自己 ChatGPT 导出整理成待审核的记忆候选清单
- 为个人聊天记录建立带原文出处的离线归档
- 基于 MemoryExtractorProvider 接口接入自选模型或记忆后端

## 场景标签

`Agent 记忆` `文档解析` · 领域:Agent 开发

## 证据(README 行号)

> L3: 一个隐私优先、离线优先的参考工具，用来把聊天导出整理成**可审计、结构化的长期记忆候选**。
> L16: 4. 再交给 **Extractor Agent / 模型提取模块**，由它真正读取内容并产出一个或多个结构化长期记忆候选。
> L93: Extractor 不是普通文本处理函数，而是记忆流水线里真正负责“提炼”的 **AI Agent / 模型模块**：它读取一条聊天来源任务，判断其中具体有哪些值得长期保留的信息，并返回一个或多个结构化 Memory Candid

## 星数曲线

```mermaid
xychart-beta
    title "Janiecc/chat-memory-refinery 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-30", "2027-01-01"]
    y-axis "stars" 17 --> 29
    line [18, 20, 21, 22, 24, 26, 27, 28, 28]
```

2026-12-04 18 → 2027-01-01 28（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `1667dddc538b` · [字段定义](../../DATASET.md)*
