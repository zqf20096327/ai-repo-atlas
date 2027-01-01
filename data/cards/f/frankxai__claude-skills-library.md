# frankxai/claude-skills-library

⭐ 54 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/frankxai/claude-skills-library) · [官网](https://frankx.ai/products/agentic-creator-os?utm_source=github&utm_medium=repo&utm_campaign=claude-skills-library) · 个人维护

**给 Claude Code 等 skills 运行时的 151 个 agent 技能与 9 个强制执行包**

两层结构的 agent 技能库：151 个自包含 SKILL.md 文件夹（覆盖 MCP 架构、代码审查、工作流、Next.js、创意制作等），以及 9 个面向 Claude Code 的 enforcement packs，通过 hooks、CI 脚本、drift checks 把建议变成强制默认。每个技能按四级 proof ladder（validated/structured/specified/proven）标注验证程度，计数由 CI 脚本核对。另附离线静态检查工具 skills-eval-kit（仅 Node、无依赖、无模型调用）。MIT 许可，商业 pack 与 Whop 免费入口并存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 151 个 SKILL.md 技能与 9 个可安装 enforcement packs
- 四级 proof ladder 从文件夹内容推断验证等级，CI 校验计数
- skills-eval-kit 离线静态检查 SKILL.md（无模型调用）
- 六个运行时适配（含 Codex MCP 包装、Gemini CLI 模板、Cursor 转换）

## 适用场景

- 为 Claude Code 或其他 skills-aware 运行时扩展领域技能
- 用 hooks 强制 agent 在产出证据前不得宣告完成
- 离线检查自己技能库的格式与描述质量

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### 151 Agent Skills for every skills-aware runtime, and 9 enforcement packs for Claude Code
> L7: Skills teach an agent a domain. Packs make the agent go through the gate. This library ships both, with provenance p
> L25: Free, offline static checks for any folder of `SKILL.md` files: frontmatter, trigger-description quality and overla

## 星数曲线

```mermaid
xychart-beta
    title "frankxai/claude-skills-library 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-18", "2026-12-30", "2027-01-01"]
    y-axis "stars" 50 --> 55
    line [51, 52, 53, 54, 54]
```

2026-12-03 51 → 2027-01-01 54（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a51f2f72be56` · [字段定义](../../DATASET.md)*
