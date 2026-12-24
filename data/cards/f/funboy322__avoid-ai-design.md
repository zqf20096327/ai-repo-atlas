# funboy322/avoid-ai-design

⭐ 199 · JavaScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/funboy322/avoid-ai-design) · 个人维护

**给 AI 生成的前端代码做设计审计并改写，去除 AI 模板痕迹**

以 SKILL.md 形式分发的 Claude Code 技能：扫描 AI 生成的前端代码，识别 93 条让人一眼看出 AI 生成的设计模式（紫色渐变、Inter 全站字体、居中 hero 三卡片，以及奶油色+赤陶色等二阶默认风格），按 P0-P2 严重级排序并给出 HTML/CSS 与 React+Tailwind+shadcn 两种修复方案。包含零依赖的 detect.mjs 扫描器（Node 18+，无需模型调用，exit code 可作 CI 门禁），rewrite 模式基于产品本身特征重写 UI 并为多页项目写 DESIGN.md 保持一致性。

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

- 93 条 AI 设计 tells 目录，按 P0/P1/P2 受众分级，含检测信号与修复方案
- 零依赖 Node 扫描器，--json 输出与 exit code 2 可作 CI 门禁
- rewrite/detect 两种模式，多页项目以 DESIGN.md 固定设计方向
- 可选 PostToolUse hook 在 Claude Code 每次编辑后即时检查

## 适用场景

- 让 AI 生成的落地页摆脱模板化外观
- 在 CI 中拦截新增的 P0/P1 设计 tells
- 审查他人代码而不修改（detect 模式）

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: **A Claude Code skill that audits AI-generated frontend code and rewrites it so it stops looking AI-generated, inclu
> L60: `scripts/detect.mjs` finds the code-certain tells with no model call and no dependencies (Node 18+):
> L89: ## Two modes

## 星数曲线

```mermaid
xychart-beta
    title "funboy322/avoid-ai-design 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 170 --> 199
    line [172, 175, 176, 177, 178, 180, 185, 186, 188, 189, 188, 190, 191, 192, 193, 192, 193, 194, 195, 196, 197]
```

2026-11-25 172 → 2026-12-24 197（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `dcaba158547f` · [字段定义](../../DATASET.md)*
