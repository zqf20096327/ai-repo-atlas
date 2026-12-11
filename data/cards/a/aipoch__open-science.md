# aipoch/open-science

⭐ 5,042 · TypeScript · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/aipoch/open-science) · [官网](https://aipoch.com/open-science) · 组织维护

**科研人员的本地优先 AI 研究工作台，可复现科学工作流**

本地优先、模型后端可配置的开源 AI 研究工作台，支持技能扩展、MCP 工具与连接器、Python/R 执行，产出可追溯的 artifacts。核心机制包括 .science 研究包（分享对话分支、文件版本与验证证据）和 Research Film（从会话记录生成带英文旁白的演示，可导出 HTML 播放器或 MP4）。提供 macOS/Windows/Linux 桌面应用与独立 CLI/Web UI，v1.4.3 新增离线语音输入、PubMed 检索导入与浏览器端工作流。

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

- .science 研究包导出与只读导入，可回溯图表到输入
- Research Film 从会话记录生成演示视频（HTML/MP4）
- 通过 MCP 服务器（core/research/literature）接入外部 agent 客户端
- 离线语音听写与 PubMed 文献检索导入

## 适用场景

- 把研究结果打包成 .science 包供他人核查证据链
- 在本地用自有模型后端运行 AI 科研 agent 工作流
- 让外部 agent（如 Claude Code、Codex CLI）通过 MCP 操作研究项目
- 将完成的会话分支生成为可演示的 Research Film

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
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 4978 --> 5662
    line [5522, 5525, 5528, 5531, 5538, 5543, 5545, 5551, 5555, 5557, 5561, 5571, 5575, 5581, 5585, 5591, 5595, 5601, 5605, 5529, 5533, 5035, 5036, 5042, 5042]
```

2026-11-12 5,522 → 2026-12-11 5,042（-480）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `71f8c96988ba` · [字段定义](../../DATASET.md)*
