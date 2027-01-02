# frankxai/claude-skills-library

⭐ 54 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/frankxai/claude-skills-library) · [官网](https://frankx.ai/products/agentic-creator-os?utm_source=github&utm_medium=repo&utm_campaign=claude-skills-library) · 个人维护

**面向 Claude Code 等运行时的 151 个 Agent Skills 目录与 9 个强制包**

以 SKILL.md 文件夹形式提供 151 个覆盖 MCP、代码评审、工作流、Next.js、创意生产等领域的 agent 技能，并附 9 个 pack：除打包技能外还带 hooks、CI 脚本与漂移检查，把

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

- 151 个自包含 SKILL.md 技能，按证明阶梯标注验证程度并随 CI 自检计数
- 9 个带 hooks/CI 强制机制的 pack，如 estate-guard 拦截危险操作、risk-classifier 未知即失败
- Skills Eval Kit：离线静态检查技能文件夹（frontmatter、描述重叠、泄露密钥等）
- 提供 Codex、Gemini CLI、Cursor 等六个运行时的适配说明

## 适用场景

- 为 Claude Code 或其他支持 skills 的运行时批量安装领域技能
- 用 pack 给团队仓库强制执行代码评审与 web 质量门槛
- 离线检查自己已有的技能文件是否有坏链、模糊描述或泄露密钥

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: ### 151 Agent Skills for every skills-aware runtime, and 9 enforcement packs for Claude Code
> L7: Skills teach an agent a domain. Packs make the agent go through the gate. This library ships both, with provenance p
> L146: |**Skills**|151 self-contained `SKILL.md` folders. Spec-validated frontmatter, trigger-rich descriptions, deep gui

## 星数曲线

```mermaid
xychart-beta
    title "frankxai/claude-skills-library 星数(近 5 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-18", "2026-12-30", "2027-01-02"]
    y-axis "stars" 50 --> 55
    line [51, 52, 53, 54, 54]
```

2026-12-04 51 → 2027-01-02 54（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `81b607f43d94` · [字段定义](../../DATASET.md)*
