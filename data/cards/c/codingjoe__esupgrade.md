# codingjoe/esupgrade

⭐ 15 · JavaScript · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/codingjoe/esupgrade) · 个人维护

**自动升级 JavaScript/TypeScript 语法以匹配 Baseline 兼容性**

读取 JS/TS/JSX/TSX 等七类文件，将 var、字符串拼接、传统 for 循环、Object.assign 等旧写法转换为基于 Web Platform Baseline 的新语法，默认采用 widely available 策略，可用 --baseline newly-available 放宽。通过 npx CLI 运行，支持以 pre-commit 或 husky 钩子集成进开发流程，也可作为 Claude Code 技能由 Agent 分析代码并建议转换。转换仅作用于可静态验证类型的代码，且列出多种不转换的边界情况以保持语义。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Web Platform Baseline 的语法转换，默认 widely available 策略
- 支持 pre-commit 与 husky 钩子自动集成
- 可作为 Claude Code 技能由 Agent 分析并建议转换
- 列出转换边界与不转换条件以保持语义

## 适用场景

- 把存量 JS/TS 代码库批量升级到现代语法
- 用 pre-commit/husky 钩子在提交时自动升级语法
- 在 Claude Code 中对选中代码获取升级建议

## 场景标签

 · 领域:开发工具/代码转换

## 证据(README 行号)

> L11: esupgrade is safe and meant to be used automatically on your codebase.
> L64: esupgrade is available as a skill in [Claude Code]. The plugin is distributed via the codingjoe/claude-plugins mark
> L75: All transformations are based on [Web Platform Baseline][baseline] features. Baseline tracks which web platform fea

## 星数曲线

```mermaid
xychart-beta
    title "codingjoe/esupgrade 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `008ce40683bb` · [字段定义](../../DATASET.md)*
