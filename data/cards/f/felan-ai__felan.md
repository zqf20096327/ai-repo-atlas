# felan-ai/felan

⭐ 21 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/felan-ai/felan) · 组织维护

**面向开发者的模型可移植编码 agent，以成本效率与可验证任务为核心**

一个本地终端编码 agent，围绕"优化只在任务成功时才计数"的规则设计：通过模型路由（planner 到 implementation 模型的同会话交接）、渐进式嵌套上下文、RTK 命令输出压缩、显式任务图与本地项目记忆来降低 API 等价成本，并用 `/savings` 与基准评测报告估算节省。以 npm 包分发，需 Node.js 22.19+，支持 macOS/glibc Linux/原生 Windows（x64/arm64）。README 声明其为主机应用而非沙箱，普通 shell 与文件操作不受沙箱限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型路由 Prewalk：规划与实现可在同会话使用不同模型
- 六个扩展的受控基准：汇总成本较基线降低 46.7%（单项 14.5%–66.0%）
- tracked 异步子代理、任务图、结构化提问等工作流扩展
- `/savings` 与 Powerline 页脚报告估算的 API 等价成本节省

## 适用场景

- 在终端中委派编码任务并按质量门控验证结果
- 通过模型路由与上下文压缩降低 API 调用成本
- 用任务图与子代理管理多步骤软件工作
- 在 CI/headless 场景以 jsonl 事件模式运行 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L4:  An open-source, model-portable coding agent built for cost-efficient,
> L13: Felan Code is built around one rule: an optimization only counts when the task still
> L121: `@felan-ai/felan` is the package for Felan Code, the account-free local terminal

## 星数曲线

```mermaid
xychart-beta
    title "felan-ai/felan 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-26 21 → 2026-12-25 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `b620f887083b` · [字段定义](../../DATASET.md)*
