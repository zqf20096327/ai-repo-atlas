# Thomaszhou22/prompt-optimizer-skill

⭐ 29 · NOASSERTION · 推送 2026-11-15 · [GitHub](https://github.com/Thomaszhou22/prompt-optimizer-skill) · 个人维护 · 中文 README

**给 AI 助手用户的一套提示词模板库与优化技能**

以 SKILL.md 技能形式分发的提示词优化资源：内置从 7 个仓库精选的 3,344 条模板，按 14 个类别组织，配合宿主 AI 做 LLM 元提示优化，双引擎可切换（template-first / LLM-only / template-only）。按平台能力分级给出安装方式：OpenClaw 全功能，Claude Code、Cursor、Gemini CLI、Cline、Aider 需复制文件夹并在配置文件中引用，ChatGPT Custom GPT 仅支持粘贴精简版指令。默认配置为 Lite 模板库与 Coding 类别，提供 5 维度质量评分与迭代优化模式，状态持久化仅部分平台支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3,344 条模板来自 7 个仓库，按 14 个类别加载以控制 token 消耗
- 双引擎：模板匹配 + 宿主 AI 元提示优化，声明零额外 API 成本
- 按 7 个平台分别给出兼容性矩阵与安装说明
- 提供 5 维度前后对比评分与 4 种优化模式

## 适用场景

- 在支持的 AI 编码助手中通过一句指令开启提示词优化
- 按写作/编程/商业等类别检索现成提示词模板
- 对已有提示词做迭代改进并查看评分对比

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: > **Dual-Engine Prompt Optimization Skill** — Template matching (3,344 library) + LLM meta-prompting (host AI as opt
> L21: **Install:** Place in `skills/prompt-optimizer/` directory. OpenClaw auto-detects.
> L254: Curated from 7 major repositories, **3,344 prompts total**:

## 星数曲线

```mermaid
xychart-beta
    title "Thomaszhou22/prompt-optimizer-skill 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 25 --> 30
    line [26, 27, 28, 29, 29]
```

2026-11-26 26 → 2026-12-25 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `8a132e8b24fd` · [字段定义](../../DATASET.md)*
