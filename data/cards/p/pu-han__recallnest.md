# pu-han/recallnest

⭐ 4 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/pu-han/recallnest) · [官网](https://pu-han.github.io/recallnest/) · 个人维护 · 中文 README

**给 DeepSeek Harness Agent 的本地长期记忆插件**

作为 DSH（DeepSeek Harness）插件的本地长期记忆库：Agent 通过 16 个工具读写记忆，插件每轮检索相关记忆并压缩注入上下文。核心机制包括 BM25+bge-m3 向量+PPR 图增强+PRF 的 4 路召回与 RRF 融合、FSRS 式强度排序与衰减巩固、Episode→Event→Fact 事件图谱、冲突裁决与语义合并，写入侧默认对 PII 做 AES-256-GCM 加密并提供审计链。数据以 JSONL 存于本机；零配置时退化为纯词法检索，语义检索需一键安装向量运行时（llama.cpp/兼容端点）。要求 DSH 与 Node ≥22.13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个记忆工具与 4 路召回（BM25/向量/图增强/PRF），RRF 融合加可选 cross-encoder 重排
- 记忆生命周期：FSRS 式衰减排序、语义合并、冲突裁决、周期巩固与休眠/软删
- 含 PII 的新写入默认自动加密落盘，审计页可查每次注入决策链
- 支持多作用域隔离（global/project/session），Android/Termux 至多平台实测

## 适用场景

- 让 Agent 记住我的偏好、事实、流程与决策并在后续任务自动召回
- 多项目/多会话场景下隔离记忆，避免互相污染
- 本机离线运行记忆库，敏感数据不出设备
- 通过审计面板查看每次记忆注入的触发原因与决策链

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **RecallNest · 拾忆 —— 给 DeepSeek Harness 的本地长期记忆：自研 MDK 内核 · 事件图谱 · 16 个工具 · 4 路召回 · 会衰减会巩固 · 数据不出本机**
> L42: > **本仓库是 DSH 记忆系统的独立维护版，也是唯一维护源。**
> L51: Agent 用 16 个工具读写记忆；插件每一轮把相关记忆检索出来、压缩成上下文注入；记忆有强度、会衰减、

## 星数曲线

```mermaid
xychart-beta
    title "pu-han/recallnest 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-21"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-20 4 → 2026-12-21 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e7fce9b855dd` · [字段定义](../../DATASET.md)*
