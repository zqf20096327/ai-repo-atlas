# mblode/agent-skills

⭐ 252 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/mblode/agent-skills) · [官网](https://blode.co/agent-skills) · 个人维护

**给编码 agent 按需安装的 UI/文档/PR/发布审查技能集**

一组按需加载的编码 agent 技能，按 Architecture、Design、Writing、Quality、Shipping、Authoring 六类组织，覆盖代码库架构设计、UI 设计与验证、文案写作、可访问性/排版/SEO 审计、PR 审查与发布流水线等；通过 npx skills 命令安装到 Codex、Claude Code 等 agent，另含面向人类的 Taste Training 课程。MIT 许可。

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

- 六类技能：架构、设计、写作、质量、发布、Authoring
- npx skills 一条命令安装到多个编码 agent
- ui-verification 运行九项浏览器探测并复核前后截图
- ax-audit/dx-audit 分别提供 24/38 条规则审计

## 适用场景

- 给编码 agent 加装 PR 审查与发布自动化技能
- 对前端项目做 UI 与排版规范审计
- 让 agent 按统一指令文件协作（agents-md）

## 场景标签

`编码 Agent` `教程课程` · 领域:编码与开发

## 证据(README 行号)

> L5: UI audits, typography, docs, PR review, and releases. On-demand skills for coding agents.
> L12: npx skills add mblode/agent-skills -g --agent codex claude-code -y

## 星数曲线

```mermaid
xychart-beta
    title "mblode/agent-skills 星数(近 20 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 206 --> 254
    line [210, 211, 215, 216, 220, 223, 226, 227, 229, 231, 236, 239, 240, 242, 244, 245, 246, 248, 249, 250]
```

2026-11-18 210 → 2026-12-17 250（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `ac1ee65cf4b9` · [字段定义](../../DATASET.md)*
