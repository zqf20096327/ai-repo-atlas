# aipoch/open-science

⭐ 4,586 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/aipoch/open-science) · [官网](https://aipoch.com/open-science) · 组织维护

**科研人员的本地优先 AI 研究工作台，产出可复现的研究记录**

本地优先、模型后端可配置的桌面研究工作台，覆盖 macOS/Windows/Linux。围绕研究项目组织会话，可附加文件、选择模型与审批模式，执行带溯源记录（Provenance）的任务；提供 Python/R 执行环境、可扩展 Skills、MCP 工具与连接器。核心机制是 .science 研究包：导出会话分支、文件版本、Notebook 记录与验证证据供他人导入核查；另可将会话生成带英文旁白的研究影片（HTML/MP4）。安装途径包括安装包、WinGet、Homebrew、独立 CLI 归档与 npm 包（npm 需 Node.js 22.13.0+）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .science 研究包：导出会话、文件版本与验证证据，可只读导入并溯源图表
- 通过 MCP 暴露 Core/Research/Literature 服务器，接入外部 agent 客户端
- 本机转录的浏览器语音输入与本地语音旁白模型
- Python/R 执行与可追溯的 Artifact 输出

## 适用场景

- 分享研究结果时附带完整证据链供他人核查
- 在本地桌面环境中用 LLM 驱动带审批的研究任务流
- 把外部 agent 接入本地文献与研究工具的 MCP 服务
- 将研究过程录制成可演示的影片

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3:  AIPOCH Open-Science is a local-first open-source AI research workbench for reproducible science, with flexible mode
> L60: **Hand off a result with a `.science` package.** Export the conversation branches, file versions, Notebook records,
> L127: 2. Attach files, select a model and approval mode, then send the task. Use `@` to reference project files or `/` t

## 星数曲线

```mermaid
xychart-beta
    title "aipoch/open-science 星数(近 25 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 4480 --> 5707
    line [5538, 5543, 5545, 5551, 5555, 5557, 5561, 5571, 5575, 5581, 5585, 5591, 5595, 5601, 5605, 5529, 5533, 5035, 5036, 5042, 4961, 4962, 4964, 4970, 4582]
```

2026-11-17 5,538 → 2026-12-16 4,582（-956）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `31ce9b43c6f7` · [字段定义](../../DATASET.md)*
