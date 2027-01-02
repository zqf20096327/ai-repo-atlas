# tinyfizz/fizzjs

⭐ 3 · JavaScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/tinyfizz/fizzjs) · [官网](https://fizzjs.tinyfizz.com) · 组织维护 · 中文 README

**面向 AI 编码代理与 H5/小游戏团队的轻量 2D 游戏引擎**

基于 HTML5 Canvas 的 2D 休闲游戏引擎，体积压缩后约 26–35 KiB，核心采用零 DOM 契约设计以适配浏览器、移动 WebView 及微信/抖音小游戏宿主。面向两类用户：AI 编码代理与 AI 驱动的创作者——提供声明式安全区布局、内置 game juice、可选骨骼动画包，并通过 headless Node.js 验证、SKILL.md、REFERENCE.md、llms.txt 等 AI 资源支持无浏览器环境下的编写与验证；以及多渠道小游戏团队。附引擎对比矩阵、十一个可玩示例与基准测试脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零 DOM 核心契约，兼容微信/抖音/TikTok 等受限小游戏宿主
- Headless Node.js 确定性验证（RNG、scoped timers/tweens）配合 AI Skill 资源
- 声明式安全区布局（SafeBox2D/Stack2D/Grid2D）自适应刘海与 DPR
- 包体积预算约束（core 9 KiB / 含 2D 26 KiB / 含 juice+web 35 KiB gzip）

## 适用场景

- 开发可发布到微信/抖音小游戏平台的 2D 休闲游戏
- 让 AI 编码代理编写并通过 Node.js 无头环境验证游戏逻辑
- 开发移动 WebView 内嵌小游戏或可玩广告

## 场景标签

 · 领域:游戏开发/引擎

## 证据(README 行号)

> L27: 1. **AI Coding Agents & AI-Driven Creators (Claude, Cursor, Antigravity, ChatGPT)**
> L36:  - **Contract-safe zero-DOM core**: `fizzjs/core`, `fizzjs/2d`, and `fizzjs/juice` never touch `window`, `document`
> L37:  - **Portable host architecture**: Swap `HostAdapter` without rewriting gameplay logic — from browsers and headless

## 星数曲线

```mermaid
xychart-beta
    title "tinyfizz/fizzjs 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ed55c8a0760b` · [字段定义](../../DATASET.md)*
