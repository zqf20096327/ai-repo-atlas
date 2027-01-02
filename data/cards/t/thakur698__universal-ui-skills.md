# thakur698/universal-ui-skills

⭐ 13 · TypeScript · MIT · 推送 2026-10-05 · [GitHub](https://github.com/thakur698/universal-ui-skills) · [官网](https://universal-ui-skills.vercel.app) · 个人维护

**为 AI 编码 agent 提供的 UI 设计技能集，约束界面生成质量**

一组以 agent skills 形式分发的 UI 设计规则集，共含 26 个技能，其中 10 个技能组成 V2 Adaptive Design Engine 编排流程：从产品简报提取设计解读、以 1-10 的设计参数面板控制指标、强制参考分析、结构化布局组合、内部批评循环（BUILD→CRITIQUE→FIX→RENDER）以及二值 pre-flight 检查。通过 `.design/` 目录跨会话持久化设计决策。技能覆盖 Web、React、Flutter、移动端、动画、无障碍与视觉 QA，通过 `npx skills add` 安装，MIT 许可。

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

- 26 个技能，含由 ui-master 编排的 10 技能 V2 设计引擎流水线
- 11 个 1-10 数值设计参数（dials）用于可量化控制界面输出
- ui-visual-critic 内部对抗循环与 ui-preflight 二值 PASS/FAIL 检查
- .design/ 目录持久化设计决策，跨会话防止默认复用旧方案

## 适用场景

- 让 AI 编码 agent 生成有明确设计方向的前端界面
- 为 React/Flutter/移动端项目约束 AI 产出的视觉与无障碍质量
- 在交付前对 AI 生成的 UI 做机械化的 pre-flight 检查

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: > **An adaptive design engine for AI coding agents.**
> L13: Universal UI Skills replaces the generic `Prompt → Code` cycle with a rigorous **V2 Adaptive Design Engine**. It fo
> L114: npx skills add https://github.com/thakur698/universal-ui-skills

## 星数曲线

```mermaid
xychart-beta
    title "thakur698/universal-ui-skills 星数(近 2 点)"
    x-axis ["2026-10-18", "2026-10-24"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-10-18 5 → 2026-10-24 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e6496dbcce19` · [字段定义](../../DATASET.md)*
