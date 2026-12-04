# aipoch/open-science

⭐ 5,529 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/aipoch/open-science) · [官网](https://aipoch.com/open-science) · 组织维护 · 中文 README

**面向科研人员的本地优先 AI 研究工作台，产出可复现研究包**

本地优先、模型后端可配置的开源桌面研究工作台，覆盖 macOS、Windows 与 Linux。核心工作流为创建研究项目、描述目标并附带文件、选择模型与审批模式后由 agent 执行 Python/R 代码；结果带 Provenance 溯源证据。可将对话分支、文件版本与验证证据导出为 .science 研究包供他人导入审查，或生成带英文旁白的 Research Film（HTML 播放器/MP4）。提供桌面安装包、独立 CLI 与 Web UI；通过 MCP 服务器（core/research/literature 三组）接入外部 agent 客户端。导入的会话为只读，且不复制原配置的凭据。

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

- .science 研究包：导出对话分支、文件版本与验证证据，接收方可溯源审查
- Research Film：从会话记录生成带英文旁白的 HTML 播放器或 MP4
- 通过 MCP 三组本地服务器（core/research/literature）接入外部 agent 客户端
- 内嵌 Python/R 执行与 Notebook 管理，Artifacts 按轮次归组并批量下载

## 适用场景

- 本地运行 agent 完成数据分析并保留每步证据链
- 把研究结果打包给同行复现和核查
- 给已有的 coding agent 客户端挂接科研工作台工具

## 场景标签

`数据分析` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L3:  AIPOCH Open-Science is a local-first open-source AI research workbench for reproducible science, with flexible mode
> L60: **Hand off a result with a `.science` package.** Export the conversation branches, file versions, Notebook records,

## 星数曲线

```mermaid
xychart-beta
    title "aipoch/open-science 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 5330 --> 5630
    line [5409, 5414, 5355, 5494, 5510, 5515, 5522, 5525, 5528, 5531, 5538, 5543, 5545, 5551, 5555, 5557, 5561, 5571, 5575, 5581, 5585, 5591, 5595, 5601, 5605, 5529]
```

2026-11-01 5,409 → 2026-12-04 5,529（+120）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `6159aaf8ad17` · [字段定义](../../DATASET.md)*
