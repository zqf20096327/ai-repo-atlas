# sudoingX/fish-pond

⭐ 5 · JavaScript · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/sudoingX/fish-pond) · 个人维护

**给编程 Agent 的提示词基准：跑完生成 3D 锦鲤池并按 17 项测试评分**

一个面向 agentic coding 模型的提示词基准：把仓库和 PROMPT.md 交给任意编程 Agent，由其在空 src/ 目录中构建 Vite + Three.js 锦鲤池项目。规范、15 项 Vitest 验收测试与 2 项 Playwright 视觉门禁随仓库提供，模型不生成其余代码，保证每次运行从相同文本起步、按相同测试评分。评分要求 npm test 15/15、npm run smoke 2/2 全绿，git status 仅含 src/。运行需 Node.js 18+ 与 npm，视觉门禁需通过 Playwright 安装 Chromium。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 项 Vitest 验收测试加 2 项 Playwright 视觉门禁的统一评分机制
- 纯文本模型可用：颜色/尺寸/位置均以数值写出并由 smoke test 校验
- 仓库不含模型生成代码，保证各次运行起点一致

## 适用场景

- 对比不同编程 Agent 在同一提示词下的构建结果
- 自评一次运行：检查 src/ 边界后跑 npm test 与 npm run smoke
- 记录并分享模型的运行环境与测试结果

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L3: A prompt benchmark for agentic coding models, by @sudoingX.
> L5: Give a coding agent this repo and one prompt, and it builds a 3D koi pond in Three.js into an empty `src/` folder. T
> L27: |`tests/fish_pond.acceptance.test.js`|the 15 acceptance tests (Vitest)|

## 星数曲线

```mermaid
xychart-beta
    title "sudoingX/fish-pond 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-07"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-02 5 → 2026-12-07 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `27159b3dcc87` · [字段定义](../../DATASET.md)*
