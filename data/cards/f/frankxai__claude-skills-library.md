# frankxai/claude-skills-library

⭐ 51 · Python · MIT · 推送 2026-12-05 · [GitHub](https://github.com/frankxai/claude-skills-library) · [官网](https://frankx.ai/products/agentic-creator-os?utm_source=github&utm_medium=repo&utm_campaign=claude-skills-library) · 个人维护

**给 Claude Code 及 skills 运行时的 121 个 Agent Skills 与 8 个执行包**

以 MIT 许可发布两层内容的技能库：一层是 121 个自包含的 SKILL.md 技能文件夹，按 11 个类别（AI 编排、MCP/SDK、Web 前端、内容创作、文档处理等）组织，经 CI 校验 frontmatter 并自动核对计数；另一层是 8 个可安装的 enforcement packs，通过 hooks、CI 脚本、漂移检测等机制在工作流中设置门禁（如 UI 变更需附审计、PR 按八类风险分类）。第三方技能固定到上游 commit 并可再同步。支持三种安装方式：Claude Code 插件市场、skills.sh（npx）、git clone 复制。库自身承认 28 个技能带 eval 套件但均未发布运行结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 121 个 SKILL.md 技能按 11 类组织，README 计数在 CI 中与文件树自动核对
- 8 个 enforcement packs 以 hooks/CI 脚本/漂移检测强制执行工作流门禁
- 包内 11 个第三方技能固定到上游 commit 并附上游许可证
- 提供 Claude Code 插件、npx skills、git clone 三种安装路径及六个运行时适配说明

## 适用场景

- 为 Claude Code 或兼容运行时批量安装领域技能
- 给团队仓库安装强制性的工作流门禁与验收证据机制
- 设计 MCP 服务器、代码审查、Next.js 等任务时按需触发对应技能

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: ### 121 Agent Skills for every skills-aware runtime, and 8 enforcement packs for Claude Code
> L95: |**Skills**|121 self-contained `SKILL.md` folders. Spec-validated frontmatter, trigger-rich descriptions, deep guid
> L158: `scripts/generate_catalog.py`. **121 skills** across 11 categories.

## 星数曲线

```mermaid
xychart-beta
    title "frankxai/claude-skills-library 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-11", "2026-11-12", "2026-11-18", "2026-11-23", "2026-11-28", "2026-12-06"]
    y-axis "stars" 45 --> 52
    line [47, 46, 47, 48, 49, 51, 51]
```

2026-11-06 47 → 2026-12-06 51（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `066cd73d3c63` · [字段定义](../../DATASET.md)*
