# kenz1117/dsh-engram

⭐ 94 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/kenz1117/dsh-engram) · [官网](https://kenz1117.github.io/dsh-engram/) · 个人维护 · 中文 README

**DeepSeek Harness 的本地跨会话长期记忆插件**

基于纯本地 SQLite 的 agent 跨会话长期记忆插件，零外部服务、零 API Key、零 Docker，一条 dsh plugin 命令装完即用。提供 24 个窄参数 engram_* 工具覆盖保存/检索/事实链/审计/蒸馏/信念/复习；混合检索用 FTS5（中文 2-gram）与随包 WASM 本地嵌入模型 RRF 融合，嵌入失败降级纯关键词。关键机制包括证据门（engram_assess 代码强制三条件）、来源三级溯源审计、SM-2 间隔重复复习、提示注入防护与入库脱敏。默认自动摄取关闭，面板支持中英俄文。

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

- 24 个窄参数 agent 工具覆盖记忆全生命周期
- FTS5 + 本地向量（随包 WASM 引擎）RRF 混合检索，离线运行
- 证据门由代码强制：声称充足+有效证据+nextStrategy=answer 三者齐备
- SM-2 间隔重复复习：只给坐标与门牌线索，不给正文

## 适用场景

- 给 coding agent 加装跨会话记忆，让它记住用户偏好与项目约定
- 把历史会话逐轮回填进记忆库并按作用域分库
- 审计记忆来源链、取代链与矛盾边
- 导出 Obsidian/Logseq 友好的 Markdown 镜像作为私人知识库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Local-first long-term memory for your coding agent.
> L6: 纯本地 SQLite 的跨会话长期记忆： 零外部服务 · 零 API Key · 零 Docker ，一条命令装完即用。
> L117: - **跨会话记忆**：会话开始注入用户画像摘要（条数 + token 预算双重上限，可配；`engram_profile_edit` 维护的 curated 画像优先于派生事实），Agent 天然"记得"你是谁、在做什么；工具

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `d598b1e2443e` · [字段定义](../../DATASET.md)*
