# funboy322/avoid-ai-design

⭐ 194 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/funboy322/avoid-ai-design) · 个人维护

**给 AI 生成的前端代码做审计并重写、去除 AI 模板化设计痕迹的 Claude Code 技能**

以 SKILL.md 形式分发的 Claude Code 技能，扫描 AI 生成的前端代码并标记两类模板化默认设计：紫色/靛蓝渐变一类的一阶痕迹，以及奶油色+赤陶色、单色 accent 等二阶默认。内置 90 条 tell 目录，按 P0/P1/P2 分级；附零依赖 Node 扫描器 detect.mjs，可输出 JSON、退出码 2 供 CI 使用。提供 rewrite（默认，改写文件）与 detect（仅审计）两种模式，多页任务写入 DESIGN.md 保持一致性。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 90 条设计 tell 目录，按受众感知分级 P0/P1/P2
- 零依赖扫描器 detect.mjs（Node 18+），支持 --json 与 CI 退出码
- rewrite/detect 两种模式，多页任务用 DESIGN.md 固定设计方向
- 可选 PostToolUse hook，在 Claude Code 中每次编辑后即时检查

## 适用场景

- 审计 AI 工具生成的落地页并去除模板化设计
- 在 CI 中用扫描器拦截 P0/P1 设计痕迹
- 多页产品重构时保持设计方向不漂移
- 审查不允许改动的代码时只做 detect 模式审计

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **A Claude Code skill that audits AI-generated frontend code and rewrites it so it stops looking AI-generated, inclu
> L56: `scripts/detect.mjs` finds the code-certain tells with no model call and no dependencies (Node 18+):

## 星数曲线

```mermaid
xychart-beta
    title "funboy322/avoid-ai-design 星数(近 22 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 163 --> 196
    line [165, 167, 171, 172, 175, 176, 177, 178, 180, 185, 186, 188, 189, 188, 190, 191, 192, 193, 192, 193, 194, 194]
```

2026-11-21 165 → 2026-12-20 194（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `6c6d77c69f26` · [字段定义](../../DATASET.md)*
