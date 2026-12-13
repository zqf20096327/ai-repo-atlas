# lujih/webnovel-writer-opencode

⭐ 230 · Python · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/lujih/webnovel-writer-opencode) · [官网](https://wnw.cszxorx.dpdns.org) · 个人维护 · 中文 README

**在 OpenCode 中进行长篇网文连载创作的 AI 写作系统**

基于 lingfengQAQ/webnovel-writer 重构的 OpenCode 版本，面向长篇中文网文连载，通过三层 RAG 上下文、故事合约引擎、SSOT 事件溯源、Graph-RAG 实体图谱与 6 维度审查管线应对「遗忘」「幻觉」「风格漂移」，支持 200 万字量级创作与番茄小说发布。通过 npx 安装，需 Node.js ≥22、Python 3.10+ 与 OpenCode 2.x，自 v3.2 起不再支持 OpenCode 1.x。Embedding 依赖外部 API（默认 ModelScope），叙事预报与 Canon Locks 等模块为确定性实现、不依赖 LLM。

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

- 三层 RAG 记忆 + 故事合约 + SSOT 事件溯源的上下文管理
- 6 维度结构化审查与 Code Checker 硬约束拒章
- 叙事预报生成 2-5 个候选未来分支，确定性模板实现
- Playwright 自动化发布到番茄/七猫平台

## 适用场景

- 连载到几百章仍需保持设定、伏笔一致的网文创作
- 在 OpenCode 中通过斜杠命令完成从建书到发布全流程
- 检测并修复章节间的前后矛盾与设定漂移

## 场景标签

`AI 写作` `RAG` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L52: Webnovel Writer for OpenCode 是一个面向长篇中文网文的 AI 辅助写作系统。它通过分层 RAG 检索、故事合约引擎和结构化质量审查，解决 AI 在连载创作中的"遗忘"和"幻觉"问题，支持从项目初始化到平
> L106: 所有功能通过 OpenCode 的斜杠命令调用：
> L63: **系统要求**：Node.js ≥ 22、Python 3.10+、**OpenCode 2.x**（本项目已放弃 V1 兼容，V1 请用 v3.1.x 及更早版本）。

## 星数曲线

```mermaid
xychart-beta
    title "lujih/webnovel-writer-opencode 星数(近 8 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-19", "2026-11-25", "2026-11-28", "2026-12-13"]
    y-axis "stars" 221 --> 231
    line [225, 226, 222, 226, 227, 228, 229, 230]
```

2026-10-30 225 → 2026-12-13 230（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `449342ace47f` · [字段定义](../../DATASET.md)*
