# heilcheng/awesome-agent-skills

⭐ 6,532 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/heilcheng/awesome-agent-skills) · [官网](http://agent-skill.co) · 个人维护 · 中文 README

**面向 AI 助手用户的 Agent Skills 策展目录与教程**

社区策展的 Agent Skills 清单：收录来自 Anthropic、OpenAI、Google、Hugging Face、Cloudflare、Vercel 等工程团队实际使用的 SKILL.md 技能文件，按平台与基础设施类别组织，并提供技能概念解释与三级加载机制说明。用户从目录选取技能后，通过 Claude Code /skills add、粘贴 SKILL.md URL 或 npx skills CLI 加载到兼容 agent（Claude Code、Codex、Cursor、Gemini CLI 等）中。维护方同时运营 agent-skill.co 在线目录站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录 Anthropic、OpenAI、Google、Hugging Face 等官方技能目录条目
- 说明 SKILL.md 技能的三级加载机制（Browse→Load→Use）
- 提供 npx skills CLI 与 SkillsMP、skills.sh 两种技能发现渠道
- 列出 10 个兼容 agent 平台及其文档链接

## 适用场景

- 为 Claude Code/Codex 等 agent 查找可直接加载的技能文件
- 了解 agent skills 的概念与加载原理
- 按平台浏览各公司官方维护的技能仓库

## 场景标签

`精选清单` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L11: Never heard of "agent skills" before? You're in the right place. This is a community-curated list of simple text fi
> L31: Think of **Agent Skills** as "how-to guides" for AI assistants. Instead of the AI needing to know everything upfron
> L93: ## Official Skill Directories

## 星数曲线

```mermaid
xychart-beta
    title "heilcheng/awesome-agent-skills 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6415 --> 6540
    line [6425, 6434, 6437, 6439, 6443, 6445, 6446, 6455, 6458, 6465, 6469, 6470, 6471, 6479, 6486, 6487, 6489, 6491, 6499, 6503, 6511, 6514, 6518, 6520, 6524, 6530]
```

2026-11-25 6,425 → 2026-12-24 6,530（+105）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `aa8f41aa86d2` · [字段定义](../../DATASET.md)*
