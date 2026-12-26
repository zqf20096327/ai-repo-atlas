# Desert-Ant-Labs/desert-ant-cli

⭐ 86 · Swift · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Desert-Ant-Labs/desert-ant-cli) · [官网](https://desertant.com) · 组织维护

**本地运行 LLM 与音/视/文本模型的终端 CLI，含离线聊天与 API 服务**

在 macOS、Linux、Windows 终端运行开放权重语言模型及音频、视觉、文本专用模型，权重一次下载、数据不出设备。提供终端流式聊天、离线 Web Chat（带文件夹编辑、diff 审批、备份）、OpenAI/Anthropic 兼容本地 API 服务、基准测试与硬件评分卡。专用模型包括 Voz 转写、Redact 脱敏、Eye 图像评分打标、clips 切片，可用 da flow 多模型串联。通过 MCP 服务器和 skills 把本地模型暴露给 Claude Code、Pi、Cursor、Codex 等编码代理。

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
- Voz 转写、Redact 脱敏、Eye 图像评分、clips 自动切片等专用模型命令
- OpenAI/Anthropic 兼容本地 API 服务器与 SSE 请求日志
- MCP 服务器把本地模型作为工具暴露给编码代理

## 适用场景

- 无网络环境下在终端或浏览器与本地模型对话并编辑文件夹内文档
- 给 Claude Code/Cursor 等编码代理接入本地模型和专用工具
- 批量转写音视频、脱敏文本、给照片评分打标
- 对本机硬件跑模型基准测试并导出评分卡

## 场景标签

`模型网关` `模型评测` `语音识别` `图像视频处理` · 领域:Agent 开发

## 证据(README 行号)

> L7: Run open-weight language models and specialized models for audio, text, and vision from the terminal with Desert Ant
> L201: desertant runs nine curated open-weight models on device with Metal, CUDA, Vulkan, and CPU kernels: `qwen4-35b-a3b
> L179: `da mcp` runs a local Model Context Protocol server over stdio so Claude Code, Pi, Cursor, and Codex can call ever

## 星数曲线

```mermaid
xychart-beta
    title "Desert-Ant-Labs/desert-ant-cli 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-26"]
    y-axis "stars" 82 --> 87
    line [83, 86, 86]
```

2026-12-21 83 → 2026-12-26 86（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b1da841db4bb` · [字段定义](../../DATASET.md)*
