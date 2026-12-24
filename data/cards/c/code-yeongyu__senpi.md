# code-yeongyu/senpi

⭐ 548 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/code-yeongyu/senpi) · 个人维护

**pi-mono 的扩展优先分支：为开发者提供内置扩展的编程 agent CLI**

基于 badlogic/pi-mono 的 TypeScript monorepo 分支，将上游 coding agent 更名为 senpi 并加入一组内置扩展：意图门系统提示、todo 续行循环、按模型预设提示、上下文压缩、权限系统、bash 超时控制、web 搜索/抓取等。定位为 OMO 的轻量版，以单个 CLI 二进制运行而非 opencode 插件；设计决策为其 AI 助手 Dori 调优，也可独立使用。扩展生态通过 `senpi install` 安装 pi-* 独立包（LSP、AST-grep 等）。README 明示实验性质，不建议用于生产流水线。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 复用 OMO 的意图门、动态提示、按模型预设、todo 续行等机制并保持轻量
- 内置权限系统、compaction、bash-timeout、websearch/webfetch 等扩展
- 通过 senpi install 安装 code-yeongyu/pi-* 扩展（LSP、AST-grep、评论检查等）
- 核心源码改动最小化并记录于 changes.md，保持上游合并可审查

## 适用场景

- 从 OMO 迁移并寻找轻量单二进制编程 agent 运行时
- 作为 Dori AI 助手的代码任务执行运行时
- 在终端中运行带权限控制与上下文压缩的编程 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: senpi is a senpai-name pun and a more **sane** pi with extra batteries included — a TypeScript monorepo that rebran
> L29: |**@earendil-works/pi-coding-agent**|Interactive coding agent CLI|

## 星数曲线

```mermaid
xychart-beta
    title "code-yeongyu/senpi 星数(近 18 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 523 --> 550
    line [525, 527, 528, 529, 530, 531, 533, 534, 535, 536, 538, 539, 540, 543, 544, 545, 547, 548]
```

2026-11-25 525 → 2026-12-24 548（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `ee46c7120104` · [字段定义](../../DATASET.md)*
