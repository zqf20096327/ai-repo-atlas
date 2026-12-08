# aipoch/open-science

⭐ 5,036 · TypeScript · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/aipoch/open-science) · [官网](https://aipoch.com/open-science) · 组织维护

**本地优先的科研 AI 工作台：可复现研究记录与代理工作流**

面向科研人员的桌面应用：以 Agent 会话驱动研究任务，支持 Python/R 执行、可扩展技能、MCP 工具与连接器，产出可追溯的 artifact。通过导出 .science 研究包分享对话分支、文件版本与验证证据，接收方可导入只读记录并 Fork 续作；还能从会话生成含英文解说的 Research Film（HTML/MP4）。支持 macOS/Windows/Linux 安装包与独立 CLI，模型后端由用户在首次设置时自行连接。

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

- .science 研究包：导出会话分支、文件版本与验证证据，可导入并 Fork 续作
- Research Film：由所配置模型从会话生成带英文解说的 HTML/MP4 展示
- MCP 集成：Core/Research/Literature 三组本地 stdio 服务器供外部 agent 接入
- Notebook 支持 Python/R 执行、PDF 提取与 OCR 语言包

## 适用场景

- 分享带证据链的研究结果供同行导入检查与复现
- 让外部 coding agent 通过 MCP 操作本机研究项目
- 团队内通过技能市场发布与共享技能

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3:  AIPOCH Open-Science is a local-first open-source AI research workbench for reproducible science, with flexible mode
> L60: **Hand off a result with a `.science` package.** Export the conversation branches, file versions, Notebook records,

## 星数曲线

```mermaid
xychart-beta
    title "aipoch/open-science 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4978 --> 5662
    line [5494, 5510, 5515, 5522, 5525, 5528, 5531, 5538, 5543, 5545, 5551, 5555, 5557, 5561, 5571, 5575, 5581, 5585, 5591, 5595, 5601, 5605, 5529, 5533, 5035, 5036, 5036]
```

2026-11-08 5,494 → 2026-12-08 5,036（-458）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f7f3fb22fa11` · [字段定义](../../DATASET.md)*
