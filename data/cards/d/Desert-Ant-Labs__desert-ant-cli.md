# Desert-Ant-Labs/desert-ant-cli

⭐ 86 · Swift · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Desert-Ant-Labs/desert-ant-cli) · [官网](https://desertant.com) · 组织维护

**给终端用户在本地运行 LLM 与音视频/视觉模型的 CLI**

以 CLI 形式在 macOS/Linux/Windows 本地运行开放权重语言模型及音频、文本、视觉专用模型，权重下载一次、数据不出设备。提供终端聊天、离线网页聊天（含文件夹编辑、diff 审批与备份）、本地 API 服务器（OpenAI/Anthropic 路由）、MCP 服务器、基准测试视图，以及转录、剪辑、图片打分、脱敏等专用模型命令；支持 Metal/CUDA/Vulkan/CPU 后端，通过安装脚本、Homebrew、mise、Scoop 安装。生产环境使用其托管模型需 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行 9 个精选开放权重模型，支持 Metal/CUDA/Vulkan/CPU 内核
- MCP 服务器将本地专用模型（voz/redact/emo/eye 等）暴露给编码 agent
- 离线网页聊天带分栏 diff 审查、行锁定与自动备份
- 专用模型流水线：一条命令串联降噪、转录、剪辑等多步骤

## 适用场景

- 在终端或浏览器离线与本地模型对话并编辑文件夹内文档
- 把本地转录、脱敏、图片打分等模型作为 MCP 工具接入 Claude Code/Cursor
- 在无网络或隐私要求场景下转录音频、剪出字幕片段
- 对本地硬件跑模型基准测试并导出成绩卡片

## 场景标签

`推理引擎` `模型评测` `图像视频处理` · 领域:评测与运维

## 证据(README 行号)

> L7: Run open-weight language models and specialized models for audio, text, and vision from the terminal with Desert Ant
> L179: `da mcp` runs a local Model Context Protocol server over stdio so Claude Code, Pi, Cursor, and Codex can call ever
> L201: desertant runs nine curated open-weight models on device with Metal, CUDA, Vulkan, and CPU kernels: `qwen4-35b-a3b

## 星数曲线

```mermaid
xychart-beta
    title "Desert-Ant-Labs/desert-ant-cli 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24"]
    y-axis "stars" 82 --> 87
    line [83, 86, 86]
```

2026-12-21 83 → 2026-12-24 86（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `1a2b22c9d04a` · [字段定义](../../DATASET.md)*
