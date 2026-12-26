# AnayDhawan/Components

⭐ 20 · JavaScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/AnayDhawan/Components) · [官网](https://anaydhawan.github.io/Components/) · 个人维护

**让 AI 编码代理实时抓取经过验证的动效 React/Tailwind 组件的 Skill**

一个面向 AI 编码代理（Claude Code 等）的 skill：由 SKILL.md 决策流程与 components.json 指针注册表组成，本身不含可执行代码。用户以自然语言描述动效需求后，代理匹配效果卡片（42 个 showpiece 效果、12 个普通回退组件），在构建时通过 shadcn CLI、WebFetch 或 Playwright 从 5 个源库（Aceternity、Magic UI、ReactBits、Cult UI、21st.dev）实时拉取真实组件并适配品牌 token。零依赖、需构建期网络访问与 shadcn 初始化的 React+Tailwind 工程；上游许可随组件一并传递。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 42 个 showpiece 效果与 12 个普通回退组件，来源覆盖 5 个 React+Tailwind 库
- 构建时实时抓取真实组件而非存储陈旧拷贝，上游许可随代码传递
- 强制规则：适配品牌 token、包裹 prefers-reduced-motion、移动端检查
- 提供 npx CLI 安装器，支持 Claude Code/Codex/Cursor/Gemini 多代理包

## 适用场景

- 让代理给落地页加滚动开盖 MacBook、3D 卡片等动效组件
- 用自然语言描述效果并自动匹配、安装、适配到现有品牌设计
- 需要普通表单/导航栏时走标准 shadcn 回退路径

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L48: `components` is a **sourcing** skill. It answers one question - *"which proven showpiece fits, and how do I make it
> L122: `components` is a Claude Code skill (markdown + a JSON registry - no executable code of its own).
> L3: > **Showpiece UI for AI coding agents.** Describe a *wow* effect - a laptop opening on scroll, a 3D tilt card, anima

## 星数曲线

```mermaid
xychart-beta
    title "AnayDhawan/Components 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 16 --> 21
    line [18, 17, 19, 20, 19, 20, 20]
```

2026-11-27 18 → 2026-12-26 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `99ba18ed4c01` · [字段定义](../../DATASET.md)*
