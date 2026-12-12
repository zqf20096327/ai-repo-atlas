# josephgoksu/TaskWing

⭐ 90 · Go · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/josephgoksu/TaskWing) · [官网](https://taskwing.app) · 个人维护

**给编码 agent 的编排器：并行沙箱+隐藏测试出 PR**

Go 编写的 CLI 编排工具：将一个编码任务拆分为互不重叠的文件路径，分配给多个并行隔离沙箱（boat 或 docker）中的 agent，开工前由独立会话编写隐藏验收测试，完工后在全新沙箱中运行测试并允许一次有界重试，最终合并为一个带测试结果与成本收据的 draft PR。可选按层级做模型路由（--route）。依赖 bash、git、gh 与 docker/boat，需已登录 claude。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 任务拆分为互不重叠路径后多 agent 并行构建
- 隐藏验收测试机制：worker 不可见，干净沙箱中验证
- API key 留在宿主机代理，GitHub 登录不进沙箱
- 多 agent（claude/codex/opencode/gemini）+ 可选模型路由

## 适用场景

- 跨多文件/多包的功能开发与重构并行推进
- 并行 bug 排查（taskwing hunt）
- 合并前用独立隐藏测试验证代码改动

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5:  One coding task in. Parallel sandboxed agents. Verified by a hidden exam. One draft PR out.
> L36: 2. **Parallel build:** one isolated sandbox (`boat` or `docker`) and one agent (`claude`, `codex`, `opencode`, `gem
> L49: ## Install

## 星数曲线

```mermaid
xychart-beta
    title "josephgoksu/TaskWing 星数(近 5 点)"
    x-axis ["2026-11-13", "2026-11-21", "2026-11-26", "2026-11-30", "2026-12-12"]
    y-axis "stars" 87 --> 91
    line [89, 88, 89, 90, 90]
```

2026-11-13 89 → 2026-12-12 90（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `c93f9c2c7be9` · [字段定义](../../DATASET.md)*
