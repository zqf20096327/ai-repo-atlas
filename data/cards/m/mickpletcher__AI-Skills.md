# mickpletcher/AI-Skills

⭐ 26 · Python · MIT · 推送 2026-11-04 · [GitHub](https://github.com/mickpletcher/AI-Skills) · 个人维护

**为 ChatGPT/Claude/Copilot 等平台整理可复用 AI 技能的技能库**

按平台组织（Claude/OpenAI/Microsoft/Gemini/Perplexity/Cursor）的 AI 技能仓库，收录以 SKILL.md 或 instructions.md 为源的技能与指令文件，各平台目录内含逐步实现指南：Claude 支持导入 .skill 打包文件，其余平台以粘贴指令或配置规则方式应用；含目录清单、catalog.json 机器可读清单与 SHA256SUMS 哈希记录，Gemini/Perplexity 等目录为预留区尚无已发布技能，另附贡献流程、行为评估与 MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 Claude/OpenAI/Microsoft/Gemini/Perplexity/Cursor 分平台组织技能文件夹
- Claude 技能提供 .skill 打包导入文件，SKILL.md 为可编辑源
- catalog.json 机器可读清单与 SHA256SUMS 哈希记录
- 平台速查表说明各平台主源文件与应用方式

## 适用场景

- 为 Claude/ChatGPT/Copilot 挑选现成技能并按指南安装
- 为新平台编写符合仓库规范的 AI 技能
- 通过 catalog.json 程序化检索技能元数据

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L8: A shared home for AI skills organized by platform. Shipped skills live under their platform folders; `master-skills/
> L236: |Platform|Skill folder|Main source file|How you usually apply it|
> L245: ## Complete Skill Catalog

## 星数曲线

```mermaid
xychart-beta
    title "mickpletcher/AI-Skills 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-30", "2026-12-13", "2026-12-24"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-11-25 23 → 2026-12-24 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `042a6a9a10e8` · [字段定义](../../DATASET.md)*
