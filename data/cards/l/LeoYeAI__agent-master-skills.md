# LeoYeAI/agent-master-skills

⭐ 2,296 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/LeoYeAI/agent-master-skills) · [官网](https://myclaw.ai) · 组织维护 · 中文 README

**面向 AI agent 的 3000+ 技能策展清单，跨多种 harness 使用**

从生态上游仓库每日重收录的 agent 技能集合，每个技能为符合 Agent Skills 规范的 SKILL.md 文件夹，宣称 harness 无关，附各 harness 的项目级/全局技能目录对照表。每次更新运行自动化审计门（frontmatter 校验、恶意软件检测、密钥扫描、规范符合性等硬门与报告门），曾移除六个含木马的技能并维护 blocklist。对全部技能做 harness 兼容性分级扫描（universal/host-tools/harness-bound），并提供自行运行审计脚本的命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个技能为符合 Agent Skills 规范的 SKILL.md 文件夹，兼容多个 agent 运行时
- 每次更新运行自动化审计门，含恶意软件与硬编码密钥检测
- 对技能做 harness 兼容性分级扫描并输出统计报告
- 提供 clawhub 安装与 git clone 拷贝两种获取方式

## 适用场景

- 为 Claude Code、Cursor、Gemini CLI 等工具批量获取可用技能
- 审查引入的第三方技能是否有恶意代码或密钥泄漏
- 查找 AI 写作去痕、浏览器自动化、图像生成等类目的技能

## 场景标签

`精选清单` · 领域:学习与行业

## 证据(README 行号)

> L15: **MyClaw.ai** is an AI personal assistant platform that gives every user a fully-featured AI agent running on a ded
> L21: This is a **harness-agnostic** collection: every skill is a plain `SKILL.md`
> L68: Every skill here is re-hosted from an upstream repository, so the collection

## 星数曲线

```mermaid
xychart-beta
    title "LeoYeAI/agent-master-skills 星数(近 20 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2228 --> 2302
    line [2234, 2237, 2238, 2242, 2245, 2251, 2253, 2255, 2261, 2266, 2268, 2272, 2274, 2275, 2277, 2281, 2283, 2287, 2296, 2296]
```

2026-12-03 2,234 → 2027-01-02 2,296（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `0d1b1ff5051f` · [字段定义](../../DATASET.md)*
