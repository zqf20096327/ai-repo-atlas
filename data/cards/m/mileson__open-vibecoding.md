# mileson/open-vibecoding

⭐ 149 · JavaScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/mileson/open-vibecoding) · 个人维护 · 中文 README

**给编码 Agent 提供产品/设计/研发/测试技能的协作框架**

以 npm 全局命令分发的能力增强型 Harness：在现有项目中运行 init 后，向 Codex、Claude Code、Cursor、Gemini CLI 等编码 Agent 提供按任务组合的 Skill 体系，覆盖产品诊断、交互设计、研发拆解、测试验证（Playwright/Maestro 用例与 HTML 报告）等场景。技能与项目经验以 SKILL.md 形式随仓库管理，支持能力目录查询、知识库绑定（本地目录或飞书）、冲突保留与版本迁移。需 Node.js 20.19+。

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

- 按用户意图路由组合产品、设计、研发、测试子能力，提供机器可读能力目录
- 测试用例生成与 Playwright/Maestro 端到端执行，输出带证据的 HTML 报告
- 技能与晋级经验保存为 .agents/skills/<name>/SKILL.md 随仓库管理
- 支持绑定本地目录或飞书知识库，引用附原文出处

## 适用场景

- 让现有编码 Agent 按项目规范实现功能并交付验证结果
- 按改动风险生成测试用例并留存验收证据
- 给已有产品做界面精修并对照截图核对
- 绑定团队工程知识库供 Agent 按需查询

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: **让编码 Agent 从理解需求到交付验证，按任务选用产品、设计、研发和测试能力。**
> L5: 在现有项目中接入 Codex、Claude Code、Cursor 或 Gemini CLI。你描述想解决的问题，Agent 结合仓库和已绑定的资料选择 Skill，给出方案、落实改动并交付验证结果。
> L47: 每个场景是独立子能力，统筹层按用户意图组合它们，不靠固定关键词匹配。小任务可以只用一项；复杂任务可在领域之间往返。项目安装后的路由入口为 `.agents/internal-skills/open-vibecoding-route

## 星数曲线

```mermaid
xychart-beta
    title "mileson/open-vibecoding 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-18"]
    y-axis "stars" 39 --> 159
    line [49, 135, 141, 142, 145, 147, 148, 149, 149]
```

2026-11-20 49 → 2026-12-18 149（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `294318254a0a` · [字段定义](../../DATASET.md)*
