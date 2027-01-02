# jhuse25/anti-slop-design-skills

⭐ 27 · PowerShell · MIT · 推送 2026-12-27 · [GitHub](https://github.com/jhuse25/anti-slop-design-skills) · 个人维护

**防 AI 模板化设计技能包：约束 UI、幻灯片与文档输出**

以 Claude Code 插件形式分发的技能与 agent 集合，包含三个技能（网页 UI、演示文稿、文档）与两个端到端构建 agent。每个技能通过禁用模板化特征、设置 VARIANCE/MOTION/DENSITY 参数、要求一个签名元素并执行 pre-flight 检查清单来约束生成结果，产出 DESIGN.md/DECK.md/DOC.md。技能为纯 SKILL.md 文件，也可作为上下文加载到 Cursor、Windsurf、Copilot 或原始 LLM。不依赖 MCP 或付费服务，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个技能分别覆盖 UI、pptx/Google Slides、docx/PDF 三种媒介
- pre-flight 检查清单作为发布门禁：未豁免失败即不可交付
- 媒介间继承 DESIGN.md，跨媒介保持同一品牌
- 支持 Claude Code 插件安装及任意 LLM 作为上下文加载

## 适用场景

- 为应用 UI 生成去模板化的设计系统文档
- 制作基于断言-证据结构的演示文稿
- 按 BLUF 结构与排版纪律生成文档

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: It ships as three **skills** and two **agents**:
> L20: No vendor, no MCP, no paid service. Everything runs on tools you already have.
> L61: Cursor, Windsurf, Copilot, a raw LLM or the API — the skills are plain `SKILL.md` files you load as

## 星数曲线

```mermaid
xychart-beta
    title "jhuse25/anti-slop-design-skills 星数(近 16 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 12 --> 28
    line [13, 14, 15, 16, 17, 16, 18, 19, 20, 21, 22, 24, 25, 26, 27, 27]
```

2026-12-04 13 → 2027-01-02 27（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `ab35d8facee0` · [字段定义](../../DATASET.md)*
