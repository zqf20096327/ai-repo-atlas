# Comfy-Org/comfy-cli

⭐ 1,092 · Python · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Comfy-Org/comfy-cli) · [官网](https://docs.comfy.org/comfy-cli/getting-started) · 组织维护

**安装、运行和扩展 ComfyUI 的命令行工具**

comfy-cli 提供 ComfyUI 生命周期的终端操作：一条命令完成安装与启动，管理自定义节点（安装、更新、快照、二分定位），从 CivitAI、Hugging Face 及直链下载模型，对本地服务器运行工作流（UI 格式 JSON 自动转换），并可将工作流路由到 Comfy Cloud。每个命令支持结构化 JSON 输出，附带可教 Claude/Cursor 驱动 comfy 的技能包。云端生成消耗 Comfy Cloud 订阅额度；本地运行支持 Windows/macOS/Linux。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令安装并启动 ComfyUI，含自定义节点管理与快照/二分
- comfy generate 直接调用合作图像/视频节点，无需工作流 JSON
- --where cloud 将工作流路由到 Comfy Cloud（无需本地 GPU）
- 每个命令输出结构化 --json，附 Claude/Cursor 技能包

## 适用场景

- 从终端一键安装、更新和管理 ComfyUI 及其自定义节点
- 在 CI/脚本中以非交互方式部署 ComfyUI
- 无本地 GPU 时把工作流提交到 Comfy Cloud 运行
- 为 agent 环境提供结构化 JSON 输出的 ComfyUI 操作接口

## 场景标签

 · 领域:生成式媒体/开发工具

## 证据(README 行号)

> L10: comfy-cli is a command-line tool for installing, running, and extending
> L12: generative-media engine. Set up ComfyUI, install custom nodes and models, run
> L30: - 🤖 Agent-friendly: every command emits structured `--json` envelopes

## 星数曲线

```mermaid
xychart-beta
    title "Comfy-Org/comfy-cli 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1058 --> 1094
    line [1061, 1066, 1067, 1068, 1069, 1070, 1072, 1074, 1076, 1077, 1078, 1080, 1082, 1083, 1085, 1086, 1088, 1087, 1089, 1091, 1091]
```

2026-11-25 1,061 → 2026-12-24 1,091（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3a5fb6b0aae0` · [字段定义](../../DATASET.md)*
