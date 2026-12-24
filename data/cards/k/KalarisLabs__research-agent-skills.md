# KalarisLabs/research-agent-skills

⭐ 329 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/KalarisLabs/research-agent-skills) · [官网](skills.kalarislabs.com) · 组织维护

**为 AI agent 提供学术研究技能的开源技能集（250+）**

Kalaris Labs 维护的 Agent Skills 格式技能集，覆盖科研全流程：文献检索与引用核验、基金/论文写作、统计与假设检验、伦理（IRB）申请、复现包打包等。技能以文件夹形式包含分步指令、参考笔记与可复用的 Python 校验脚本，agent 按任务需要加载。面向非程序员科研人员（学生、博后、PI、科研支撑人员），通过 skills.sh、pip、Claude Code 插件市场、安装脚本等多种方式安装；限制包括：不代跑实验、不代提交，Node.js 18+ 与脚本所需的 Python 3.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 250+ 技能覆盖科研全生命周期（选题、文献、统计、写作、投稿、伦理）
- 引用核验技能在 Crossref/DataCite/OpenAlex/arXiv 中查证每条参考文献并标记撤稿
- 带校验脚本的防幻觉机制：强制查证、标记 [UNVERIFIED]、验证门与证据输出
- MIT 许可，兼容读取开放 Agent Skills 格式的任意 agent

## 适用场景

- 让我使用的 AI 编程工具帮我检索并逐条核验论文引用
- 让 agent 按 NIH/NSF/ERC 的格式要求起草基金申请
- 跑 PRISMA 系统综述或元分析并生成可复现的复现包
- 投稿前让 agent 检查稿件统计与参考文献规范性

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: **Agent skills that help AI coding agents do real research work: find and verify papers, write grant proposals and p
> L38: ** 250+ free, open-source agent skills** for Claude Code, OpenAI Codex, Cursor, Gemini CLI, GitHub
> L39: Copilot, OpenCode, Windsurf and other tools that read the open Agent Skills format. A skill is a

## 星数曲线

```mermaid
xychart-beta
    title "KalarisLabs/research-agent-skills 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 172 --> 343
    line [186, 191, 194, 199, 202, 205, 213, 225, 228, 231, 236, 244, 255, 259, 262, 268, 274, 278, 281, 283, 293, 295, 297, 301, 315, 325, 329]
```

2026-11-25 186 → 2026-12-24 329（+143）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ebbc89a1cdd5` · [字段定义](../../DATASET.md)*
