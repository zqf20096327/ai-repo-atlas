# kenz1117/dsh-engram

⭐ 89 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/kenz1117/dsh-engram) · [官网](https://kenz1117.github.io/dsh-engram/) · 个人维护 · 中文 README

**给 DeepSeek Harness 编码 agent 的本地跨会话长期记忆插件**

纯本地 SQLite 实现的 DeepSeek Harness 跨会话记忆插件：以「记忆宫殿」信息架构组织记忆（位置当索引、固定路线定顺序），提供 23 个窄参数 engram_* 工具覆盖保存/检索/事实链/审计/蒸馏/复习全生命周期。检索为 FTS5 关键词与本地向量（随包 WASM 嵌入引擎）RRF 融合，内置证据门（engram_assess 代码强制判定）、来源三级溯源、SM-2 间隔重复复习与提示注入防护。零外部服务、零 API Key、零 Docker，一条命令安装即用，带 Web 管理面板（中英俄三语）。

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

- 23 个窄参数 agent 工具覆盖记忆全生命周期
- FTS5 + 本地向量 RRF 混合检索，嵌入引擎随包 WASM 离线运行
- 证据门由代码强制「声称充足+有效证据+策略=answer」三条件
- SM-2 间隔重复检索练习：只给坐标与门牌线索，不给正文

## 适用场景

- 让编码 agent 跨会话记住我的个人偏好与项目约定
- 不需要 Docker 和数据库即可给 agent 配长期记忆
- 审计 agent 记忆的来源会话与修改链路
- 把历史会话回填提炼进记忆库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Local-first long-term memory for your coding agent.
> L7: 23 个窄参数工具 · 混合检索（FTS5 + 本地向量 RRF）· 证据门 · 全链路审计 · SM-2 间隔重复复习 · 面板中英俄文。

## 星数曲线

```mermaid
xychart-beta
    title "kenz1117/dsh-engram 星数(近 12 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-26"]
    y-axis "stars" 77 --> 90
    line [78, 79, 80, 81, 82, 83, 85, 86, 85, 87, 88, 89]
```

2026-11-27 78 → 2026-12-26 89（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `894287c14c05` · [字段定义](../../DATASET.md)*
