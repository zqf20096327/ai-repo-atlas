# lujih/webnovel-writer-opencode

⭐ 232 · Python · GPL-3.0 · 推送 2026-12-14 · [GitHub](https://github.com/lujih/webnovel-writer-opencode) · [官网](https://wnw.cszxorx.dpdns.org) · 个人维护 · 中文 README

**在 OpenCode 中进行 200 万字长篇网文 AI 连载创作的系统**

基于 lingfengQAQ/webnovel-writer 深度重构的 OpenCode 版写作系统，通过三层 RAG 上下文、故事合约引擎、SSOT 事件溯源、Graph-RAG 实体图谱与 6 维度审查管线，处理长篇连载中的遗忘、幻觉与风格漂移问题。经 npx 初始化后，全部功能以 OpenCode 斜杠命令调用，覆盖从项目初始化、大纲规划、单章/批量写作、审查修复到导出与番茄小说发布的流程。要求 Node.js ≥22、Python 3.10+、OpenCode 2.x，GPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层 RAG 记忆 + Graph-RAG 实体图谱 + SSOT 事件溯源应对遗忘与幻觉
- 6 维度结构化审查管线（写-修循环最多 2 轮）与一致性错误密度（CED）指标
- 叙事预报生成候选未来分支，门禁分层将 LLM 语义问题降级为人工裁决标记
- Playwright 发布模块支持番茄/七猫平台

## 适用场景

- 连载百万字级网文时保持伏笔与前文设定一致
- 通过斜杠命令完成从大纲到发布的长篇写作全流程
- 用只读诊断命令核对项目数据一致性与章节状态

## 场景标签

`AI 写作` `RAG` · 领域:内容生成

## 证据(README 行号)

> L52: Webnovel Writer for OpenCode 是一个面向长篇中文网文的 AI 辅助写作系统。它通过分层 RAG 检索、故事合约引擎和结构化质量审查，解决 AI 在连载创作中的"遗忘"和"幻觉"问题，支持从项目初始化到平
> L66: npx @cszx/webnovel-writer-opencode init
> L141: - **2.x**：支持。**本项目自 v3.2 起仅支持 OpenCode 2**——`.opencode/opencode.json` 使用 V2 原生键（`$schema` + 顶层 `permissions` + `fo

## 星数曲线

```mermaid
xychart-beta
    title "lujih/webnovel-writer-opencode 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-19", "2026-11-25", "2026-11-28", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 221 --> 233
    line [222, 226, 227, 228, 229, 230, 231, 232, 232]
```

2026-11-06 222 → 2026-12-17 232（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `c7cc71fee3c2` · [字段定义](../../DATASET.md)*
