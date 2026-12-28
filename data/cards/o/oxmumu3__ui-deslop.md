# oxmumu3/ui-deslop

⭐ 8 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/oxmumu3/ui-deslop) · 个人维护 · 中文 README

**给 coding agent 用的 UI AI 味审计 Skill 与独立提示词**

提供 Agent Skill（SKILL.md）与独立提示词两种载体，指示编码代理对前端文件执行只读优先的 UI 审查：默认输出带 file:line 定位的编号报告，经用户确认后才进入编辑。内置 11 种 AI 生成 UI 模式的判定规则（8 条通用英文 + 3 条中文高频 cliché），并声明 8 类豁免以避免误删真实状态指示与品牌样式。支持经 Agent Skills CLI 安装、直接粘贴提示词，或运行零依赖的 Node 静态预扫描脚本缩小候选行范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 只读优先：默认报告带 file:line 定位，确认后才修改
- 11 种 smell 覆盖英文与中文界面文案（赋能/一站式、01/ 大标题等）
- 8 类误报豁免（同步指示器、终端等宽字体、DESIGN.md 品牌色）
- 可选 Node >=18 静态预扫描脚本，跳过 node_modules 与构建产物

## 适用场景

- 在 vibe coding 交付后让 agent 审计并清除 AI 生成的装饰性 UI
- 让 agent 按编号报告逐项确认后修复，避免过度改写
- 检查中文界面的空洞宣传文案与装饰性编号

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: A read-only-first **Agent Skill** and **standalone prompt** to spot and strip AI-generated UI slop—decorative chrome
> L23: ### 2. Install via Agent Skills CLI
> L50: ## What It Checks (11 Smells · v0.2.0)

## 星数曲线

```mermaid
xychart-beta
    title "oxmumu3/ui-deslop 星数(近 6 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 9
    line [3, 5, 6, 7, 8, 8]
```

2026-12-13 3 → 2026-12-28 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `95228df659b4` · [字段定义](../../DATASET.md)*
