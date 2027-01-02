# kenz1117/dsh-engram

⭐ 94 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kenz1117/dsh-engram) · [官网](https://kenz1117.github.io/dsh-engram/) · 个人维护 · 中文 README

**DeepSeek Harness 编码 agent 的本地跨会话长期记忆插件**

基于纯本地 SQLite 的 agent 跨会话记忆插件，随包嵌入引擎、零外部服务与 API Key。提供 24 个窄参数工具覆盖保存/检索/事实链/审计/导出/复习；混合检索用 FTS5（中文 2-gram）+ 本地向量 RRF 融合，嵌入失败降级纯关键词；带证据门（代码强制充足判定）、来源三级溯源、SM-2 间隔重复复习、入库脱敏与提示注入防护，附中英俄文 Web 管理面板。一条 npm/dsh 命令装完即用。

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

- 24 个窄参数工具覆盖记忆全生命周期
- FTS5 + 本地向量 RRF 混合检索，嵌入模型离线运行
- 证据门：engram_assess 三条件齐备才判充足
- SM-2 间隔重复复习与 Obsidian/Logseq 友好镜像导出

## 适用场景

- 让编码 agent 跨会话记住我的偏好与项目约定
- 审计每条记忆的来源会话与取代链
- 通过间隔重复练习维持 agent 的长期知识

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: dsh-engram · 记忆宫殿 — DeepSeek Harness 跨会话长期记忆插件（位置当索引 · 固定路线定顺序 · 骨架长期复用 · 标记独一无二）
> L5:  Local-first long-term memory for your coding agent.
> L57: |agent 工具面|**24 个窄参数工具**，覆盖保存/检索/事实链/时间线/审计/导出/蒸馏/信念/复习全生命周期|常见 1–3 个（只给检索）|常见 0–1 个|

## 星数曲线

```mermaid
xychart-beta
    title "kenz1117/dsh-engram 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-26", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 81 --> 95
    line [82, 83, 85, 86, 85, 87, 88, 89, 93, 94, 94]
```

2026-12-03 82 → 2027-01-02 94（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `25ce8a8ebcd0` · [字段定义](../../DATASET.md)*
