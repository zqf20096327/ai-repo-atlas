# officecli/officecli

⭐ 117 · Shell · MIT · 推送 2026-12-08 · [GitHub](https://github.com/officecli/officecli) · [官网](https://officecli.io) · 组织维护 · 中文 README

**给终端与自动化流程用提示词生成可编辑 Office 文件的 CLI**

OfficeCLI 是一个命令行工具，把自然语言提示转换为可编辑的 PPTX、DOCX、XLSX、基于工作簿的报告及独立图片输出，可在终端、脚本、CI 任务或自动化流程中运行。默认提供托管匿名试用（首次运行无需本地模型端点或 API key），额度用尽后可购买 hosted key，或切换 External Mode 接入自有模型端点。可选为 Claude Code、Codex、OpenClaw 等 agent 提供 skill 安装脚本。仓库本身只含安装文档、demo、脚本与 skill 封装，不含完整实现；生成结果默认写入 ./output，可用 --no-publish 仅本地输出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令生成 PPTX/DOCX/XLSX/报告/图片，输出为可编辑文件
- 托管试用默认可用，External Mode 支持自带 LLM 端点
- 可选 Claude Code/Codex/OpenClaw agent skill 集成
- 提供含 prompt 与 metadata 的可复现 demo 画廊及 PPTX 结构评分

## 适用场景

- 用提示词快速生成可编辑的幻灯片、文档和工作簿
- 在 CI 或脚本中自动产出报告文件
- 让本地 agent 通过 skill 把 Office 任务路由到该 CLI
- 把已有 XLSX 工作簿转成可读报告

## 场景标签

`图像生成` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L13: OfficeCLI is a command-line tool that turns natural-language prompts into editable Office files and
> L59: Hosted anonymous trial access is available by default, so the first run does not require a local model
> L311: Yes, when the local `officecli` runtime is installed and configured. The repository tells the agent how

## 星数曲线

```mermaid
xychart-beta
    title "officecli/officecli 星数(近 6 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-18", "2026-12-19"]
    y-axis "stars" 114 --> 118
    line [115, 116, 115, 116, 117, 117]
```

2026-11-20 115 → 2026-12-19 117（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `d8256a302257` · [字段定义](../../DATASET.md)*
