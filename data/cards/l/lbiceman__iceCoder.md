# lbiceman/iceCoder

⭐ 85 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/lbiceman/iceCoder) · 个人维护 · 中文 README

**自托管的桌面与移动端 AI 编程 agent**

自托管运行的 AI 编程 agent，提供 Electron 桌面端与移动 H5 界面（同一 bundle，路由 #/m/*）。核心是模型主导的 Harness 循环：模型决定何时读文件、编辑代码、运行命令；支持 Plan 模式、并行子 agent（task 工具、写租约）、定时任务、Markdown 文件记忆（无外部向量库）、技能文件与用户规则、检查点回滚。API 为 OpenAI 兼容格式，启动时配置 API key。安装提供 Windows 安装包或需 Node.js 22+ 的 CLI tarball。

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

- 模型主导的 Harness 循环，含权限规则与失败熔断阶梯
- 子 agent 并行执行，写租约防止并发编辑同一文件
- Markdown 文件记忆，五级结构化存储，无需向量数据库
- 定时任务与检查点回滚（intent checkpoints）

## 适用场景

- 在本地自托管环境中运行 AI 编程助手
- 让子 agent 并行处理有边界的代码任务
- 定时自动执行带确认豁免的无人值守任务
- 通过移动 H5 在手机上查看与管理 agent 会话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Self-hosted AI coding agent for desktop and mobile.** Model-led agent loop with Plan mode, sub-agents, scheduled t
> L84: Like Codex, Claude Code, and OpenCode, **Harness** is one loop: the model decides when to read files, edit code, an
> L162: - **API**: OpenAI-compatible. Default path `/v1/chat/completions`, optional `/v1/responses`.

## 星数曲线

```mermaid
xychart-beta
    title "lbiceman/iceCoder 星数(近 5 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-13", "2026-11-28", "2026-12-04"]
    y-axis "stars" 81 --> 88
    line [82, 87, 86, 85, 85]
```

2026-11-01 82 → 2026-12-04 85（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `27dd24bda895` · [字段定义](../../DATASET.md)*
