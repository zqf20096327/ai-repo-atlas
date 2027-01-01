# galfrevn/typ0

⭐ 75 · C · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/galfrevn/typ0) · [官网](https://typ0.sh) · 组织维护

**轻量开源终端编程 agent：探索代码、并行试改、审查后提交**

运行于终端的编程 agent CLI：可搜索探索代码库、用 race 机制让多个 agent 在项目副本中并行尝试修复并取首个通过测试的补丁、通过 /diff /undo /redo 审查与回滚改动、用 /sandbox 控制文件与网络访问。提供 typ0 ask/commit/pr 子命令用于 shell 管道分析 diff、生成提交信息与操作 GitHub PR。支持 MCP 服务器、AGENTS.md 项目规则、ACP 客户端与 GitHub Actions。README 自述为实验性项目，建议配合版本控制使用；Windows/Android 默认无沙箱运行命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- race 并行修复机制：多个 agent 在项目副本中工作，审查首个通过测试的补丁
- /sandbox 检查文件与网络访问控制
- 首次启动自选模型提供商，可连 Ollama/LM Studio 本地模型
- 启动体积 299.8 KB、首屏 6.5 ms（README 自测基准）

## 适用场景

- 在终端里用自然语言探索和修改项目代码
- 让多个 agent 并行尝试修复失败的测试再择优审查
- 从 shell 管道分析 git diff 并生成提交信息与 PR

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  A lightweight, open-source coding agent for your terminal.
> L42: Use `/connect` to switch providers or run a local model with Ollama or LM Studio. With a ChatGPT subscription, run 
> L47: - **Compare fixes.** Give `race` a failing test. Agents work in separate copies of your project so you can review t

## 星数曲线

```mermaid
xychart-beta
    title "galfrevn/typ0 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 44 --> 77
    line [46, 51, 54, 63, 72, 75]
```

2026-12-26 46 → 2027-01-01 75（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `4fedf2a0bd31` · [字段定义](../../DATASET.md)*
