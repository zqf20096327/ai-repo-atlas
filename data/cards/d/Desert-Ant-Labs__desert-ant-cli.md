# Desert-Ant-Labs/desert-ant-cli

⭐ 89 · Swift · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Desert-Ant-Labs/desert-ant-cli) · [官网](https://desertant.com) · 组织维护

**本地运行 LLM 与音频/视觉/文本模型的终端 CLI**

在终端运行开放权重语言模型及音频、文本、视觉专用模型，权重下载到本地设备执行，不联网上传。提供终端聊天、离线网页聊天（含文件夹编辑、diff 审核）、OpenAI/Anthropic 格式本地 API 服务器、MCP 服务器与基准测试视图。支持 Metal/CUDA/Vulkan/CPU 后端，可向 Claude Code、Codex、Cursor 等编码代理注册本地工具与模型。提供安装脚本、Homebrew、mise、Scoop 等安装方式。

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

- 本地运行 9 个精选开放权重模型与 ant-scout 伴随模型，数据不出设备
- OpenAI/Anthropic 格式本地 API 服务器与 stdio MCP 服务器
- 专用模型命令：Voz 转录、Redact 脱敏、Eye 图像打标、clips 视频剪辑
- da skills 向 Claude Code、Pi、Codex 注册本地模型与工具

## 适用场景

- 在笔记本离线转录、剪辑视频并生成字幕
- 本地聊天并让模型编辑指定文件夹内的笔记
- 为编码代理提供本地 MCP 工具与模型后端
- 对比不同模型在本机硬件上的基准成绩

## 场景标签

`模型网关` `模型评测` `图像视频处理` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L7: Run open-weight language models and specialized models for audio, text, and vision from the terminal with Desert Ant
> L179: `da mcp` runs a local Model Context Protocol server over stdio so Claude Code, Pi, Cursor, and Codex can call ever
> L201: desertant runs nine curated open-weight models on device with Metal, CUDA, Vulkan, and CPU kernels: `qwen4-35b-a3b

## 星数曲线

```mermaid
xychart-beta
    title "Desert-Ant-Labs/desert-ant-cli 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 82 --> 90
    line [83, 86, 87, 89, 89]
```

2026-12-21 83 → 2027-01-01 89（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9d92d48df232` · [字段定义](../../DATASET.md)*
