# kenz1117/dsh-engram

⭐ 81 · TypeScript · MIT · 推送 2026-11-29 · [GitHub](https://github.com/kenz1117/dsh-engram) · [官网](https://kenz1117.github.io/dsh-engram/) · 个人维护 · 中文 README

**给 DeepSeek Harness 编码 agent 提供本地跨会话长期记忆的插件**

以 SQLite 为存储的 DeepSeek Harness 插件，为编码 agent 提供跨会话长期记忆：23 个窄参数工具覆盖保存、混合检索（FTS5 + 本地向量 RRF）、证据门判定、来源审计、SM-2 间隔重复复习与蒸馏。全部推理与嵌入本地完成，零外部服务、零 API Key，一条 npm/dsh 命令安装即用；配套 Web 管理面板（中/英/俄），数据可导出 Markdown/JSON 及 Obsidian/Logseq 镜像。依赖宿主 DeepSeek Harness 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：FTS5 + 本地向量 RRF 融合，嵌入离线运行、失败降级纯关键词
- 证据门：代码强制检索充足性判定，判定写入审计日志
- SM-2 间隔重复复习：只给坐标与门牌线索，先回忆后揭示
- 零外部服务零 API Key，入库脱敏与提示注入防护

## 适用场景

- 让编码 agent 在新会话记住我的偏好与项目约定
- 把历史会话回填成结构化记忆库供检索
- 需要本地部署、不依赖云服务的 agent 记忆方案

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: dsh-engram · 记忆宫殿 — DeepSeek Harness 跨会话长期记忆插件（位置当索引 · 固定路线定顺序 · 骨架长期复用 · 标记独一无二）
> L5:  Local-first long-term memory for your coding agent.
> L6: 纯本地 SQLite 的跨会话长期记忆： 零外部服务 · 零 API Key · 零 Docker ，一条命令装完即用。

## 星数曲线

```mermaid
xychart-beta
    title "kenz1117/dsh-engram 星数(近 20 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-16", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30"]
    y-axis "stars" 30 --> 85
    line [40, 41, 47, 50, 51, 53, 34, 66, 67, 69, 70, 71, 73, 75, 76, 77, 78, 79, 80, 81]
```

2026-10-28 40 → 2026-11-30 81（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `536066ee001a` · [字段定义](../../DATASET.md)*
