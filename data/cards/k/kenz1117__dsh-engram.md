# kenz1117/dsh-engram

⭐ 88 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/kenz1117/dsh-engram) · [官网](https://kenz1117.github.io/dsh-engram/) · 个人维护 · 中文 README

**DeepSeek Harness 编码 agent 的本地跨会话长期记忆插件**

基于纯本地 SQLite 的 DeepSeek Harness 插件，为编码 agent 提供跨会话长期记忆：23 个窄参数 engram_* 工具覆盖保存/检索/事实链/审计/导出/复习全流程，采用记忆宫殿信息架构（房间#桩位坐标、固定巡游路线）组织记忆，混合检索用 FTS5 与本地嵌入向量 RRF 融合，嵌入引擎为随包 WASM、模型离线推理，检索失败降级纯关键词。带证据门（engram_assess 代码强制判定）、SM-2 间隔重复、Web 管理面板（中英俄文）。零外部服务、零 API Key、零 Docker，一条命令安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 23 个窄参数工具覆盖记忆保存、检索、审计、导出与复习全生命周期
- 混合检索：FTS5（中文 2-gram）+ 本地向量 RRF 融合，嵌入离线运行，失败自动降级关键词
- 证据门机制：代码强制「声称充足+有效证据+nextStrategy=answer」三者齐备才判充足
- SM-2 间隔重复复习与来源三级溯源审计（会话/轮次/seq）

## 适用场景

- 让编码 agent 在多次会话间记住项目约定与个人偏好
- 本地环境（无外部服务、无 API Key）下运行 agent 记忆
- 用间隔重复与证据门约束 agent 检索与作答流程
- 把 agent 记忆导出为 Obsidian/Logseq 友好的 Markdown 知识库

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L1: dsh-engram · 记忆宫殿 — DeepSeek Harness 跨会话长期记忆插件（位置当索引 · 固定路线定顺序 · 骨架长期复用 · 标记独一无二）
> L5:  Local-first long-term memory for your coding agent.
> L7: 23 个窄参数工具 · 混合检索（FTS5 + 本地向量 RRF）· 证据门 · 全链路审计 · SM-2 间隔重复复习 · 面板中英俄文。

## 星数曲线

```mermaid
xychart-beta
    title "kenz1117/dsh-engram 星数(近 15 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-18"]
    y-axis "stars" 74 --> 89
    line [75, 76, 77, 78, 79, 80, 81, 82, 83, 85, 86, 85, 87, 88, 88]
```

2026-11-19 75 → 2026-12-18 88（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d3a8405cfd52` · [字段定义](../../DATASET.md)*
