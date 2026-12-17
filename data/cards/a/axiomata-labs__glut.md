# axiomata-labs/glut

⭐ 5 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/axiomata-labs/glut) · [官网](https://glut-ai.com) · 个人维护

**终端里的编码 agent：沙盒执行、变更前询问、接入任意模型**

用 Rust 编写的终端编码 agent 工具，默认不信任模型：每条命令在操作系统沙盒（macOS Seatbelt / Linux bubblewrap + seccomp）中执行，写操作经可读的许可门询问，网络经按主机询问的代理。工具调用循环对接 OpenAI 兼容、Anthropic、Responses 等多种 API，含本地模型；支持多 agent 并行面板、模型盲测竞技场、上下文压缩、变更前文件快照与断点恢复，并提供 Neovim/VS Code/JetBrains 插件。单一二进制，目前版本 0.1.2，作者自述处于早期阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每条命令在 OS 沙盒执行，.env 不可读，新主机网络访问先询问
- 可读的许可门：只读命令直接执行，rm -rf/git push/sudo 必须询问
- 接入二十多个提供商含本地模型，实时显示 token、缓存与费用并可设预算
- 多 agent 面板与模型竞技场：同一任务在 2-4 个模型上盲测对比

## 适用场景

- 让 AI 代理在受限沙盒里修测试、改代码而不碰敏感文件
- 在同一终端窗口并行运行多个编码代理
- 用固定任务基准对多个模型做时间/成本/差异对比
- 在编辑器中以 diff 形式审阅并修改代理的改动

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  A coding agent that doesn't trust its model.
> L30: what it can *do* instead of trying to detect it. It is a lean tool-calling loop over any OpenAI-compatible, Anthrop
> L41: - **Every command in an OS sandbox.** macOS Seatbelt, Linux bubblewrap with Glut's own seccomp filter. Commands

## 星数曲线

```mermaid
xychart-beta
    title "axiomata-labs/glut 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-17"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-10 4 → 2026-12-17 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `bb1c2c159a59` · [字段定义](../../DATASET.md)*
