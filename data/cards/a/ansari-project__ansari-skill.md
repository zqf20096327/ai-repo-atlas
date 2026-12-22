# ansari-project/ansari-skill

⭐ 21 · MIT · 推送 2026-11-24 · [GitHub](https://github.com/ansari-project/ansari-skill) · 组织维护

**伊斯兰知识问答的 Agent 技能：依据古兰经与圣训回答**

一个符合 Agent Skills 规范的技能包，用户提出伊斯兰教义、历史、伦理与实践问题时，技能指示 AI agent 调用 Ansari API 获取基于古兰经、真实圣训集与经典学者著作的答案，API 无需认证与 key。安装方式为将 ansari/ 目录复制到各平台的 skills 目录，或通过 zip 上传、clawhub、npx openskills 安装。注意：该仓库已于 2026-11-25 弃用，迁移至 iaser-ai/ansari，旧安装副本调用的 API 路由将在要求 key 后失效。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于古兰经、圣训集与经典学术来源回答伊斯兰问题
- 兼容 Claude、GitHub Copilot、Codex CLI、Cursor、Gemini CLI 等平台
- Ansari API 无需认证与 API key
- 提供 npx openskills 与 clawhub 通用安装途径

## 适用场景

- 在 Claude Code/Copilot 等 agent 中查询伊斯兰教义与实践问题
- 向 AI 询问古兰经与圣训出处支撑的答案
- 为支持 Agent Skills 规范的平台添加宗教知识能力

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L11: An Agent Skill that answers questions about Islamic theology, history, ethics, and practice using authentic sources
> L98: When you ask an Islamic question, the skill instructs the AI agent to call the Ansari API — a service that provides
> L13: Works with Claude (web, desktop, and Code), GitHub Copilot, OpenAI Codex CLI, Cursor, Gemini CLI, and any platform 

## 星数曲线

```mermaid
xychart-beta
    title "ansari-project/ansari-skill 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-23 21 → 2026-12-22 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c418765c9269` · [字段定义](../../DATASET.md)*
