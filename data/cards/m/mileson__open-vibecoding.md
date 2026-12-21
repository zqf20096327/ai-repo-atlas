# mileson/open-vibecoding

⭐ 149 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/mileson/open-vibecoding) · 个人维护 · 中文 README

**为编码 Agent 提供可组合能力框架：按任务选用产品、设计、研发与测试技能**

一个以 Skill 组织的编码 Agent 协作框架，在现有项目中接入 Codex、Claude Code、Cursor、Gemini CLI 等编码 Agent。用户给出任务描述，Agent 按意图路由组合产品、交互设计、研发、测试等领域的子能力，交付改动与验证结果；能力目录以机器可读 JSON 提供，业务 Skill 与晋级经验以 SKILL.md 形式随仓库管理。限制包括：需要 Node.js 20.19+ 与用户已有编码 Agent，旧版命令已移除。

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

- 按用户意图组合产品/设计/研发/测试 Skill，路由入口为 repo-local SKILL.md，提供机器可读能力目录
- 业务 Skill 与核验后经验统一保存于 .agents/skills/，随仓库管理并处理同名冲突
- test-report/project-quality 等确定性 CLI 工具生成 HTML 报告并保留执行证据
- 视觉定位与图片标注拆为内部子能力，用像素网格辅助精确位置判断

## 适用场景

- 让已有编码 Agent 按项目规范实现功能并交付验证结果
- 为功能改动按风险生成测试用例并生成 HTML 测试报告
- 给已有产品增加界面时让 Agent 沿用项目视觉语言
- 将本地目录或飞书文档绑定为 Agent 可查询的知识库

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: 在现有项目中接入 Codex、Claude Code、Cursor 或 Gemini CLI。你描述想解决的问题，Agent 结合仓库和已绑定的资料选择 Skill，给出方案、落实改动并交付验证结果。
> L48: 每个场景是独立子能力，统筹层按用户意图组合它们，不靠固定关键词匹配。小任务可以只用一项；复杂任务可在领域之间往返。项目安装后的路由入口为 `.agents/internal-skills/open-vibecoding-route

## 星数曲线

```mermaid
xychart-beta
    title "mileson/open-vibecoding 星数(近 7 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-21"]
    y-axis "stars" 140 --> 150
    line [141, 142, 145, 147, 148, 149, 149]
```

2026-11-22 141 → 2026-12-21 149（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3b7561c4cb4e` · [字段定义](../../DATASET.md)*
