# Desert-Ant-Labs/desert-ant-cli

⭐ 86 · Swift · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/Desert-Ant-Labs/desert-ant-cli) · [官网](https://desertant.com) · 组织维护

**本地运行 LLM 与音频/视觉/文本模型的终端 CLI**

以 `da` 命令行工具在本地设备运行开放权重语言模型与音频、文本、视觉专用模型：提供终端聊天、离线 Web 聊天（带文件夹编辑、diff 审阅与审批机制）、兼容 OpenAI/Anthropic 的本地 API 服务器、MCP 服务器、基准测试面板，以及转写、切片、图片打分、脱敏等专用模型命令。安装脚本会检测硬件并推荐匹配模型；权重下载后数据不离开设备。支持 Apple silicon、Linux x86_64/arm64 与 Windows x64。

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

- 本地 API 服务器兼容 OpenAI 与 Anthropic 协议
- MCP 服务器将本地专用模型暴露给 Claude Code、Pi、Cursor、Codex 等编码 agent
- 终端聊天与离线 Web 聊天带文件夹编辑、diff 预览、备份快照与逐项审批
- 专用模型命令：Voz 转写、Clips 切片、Eye 图片打分标注、Redact 脱敏

## 适用场景

- 在没有云 API 的离线环境下用终端或网页聊天
- 让编码 agent 通过 MCP 调用本地转写/脱敏/视觉模型
- 批量转写音频并把精彩片段切成带字幕的视频
- 对比本地模型在自己硬件上的基准成绩

## 场景标签

`模型网关` `模型评测` `语音识别` `图像视频处理` · 领域:Agent 开发

## 证据(README 行号)

> L7: Run open-weight language models and specialized models for audio, text, and vision from the terminal with Desert Ant
> L201: desertant runs nine curated open-weight models on device with Metal, CUDA, Vulkan, and CPU kernels: `qwen4-35b-a3b

## 星数曲线

```mermaid
xychart-beta
    title "Desert-Ant-Labs/desert-ant-cli 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 82 --> 87
    line [83, 86]
```

2026-12-21 83 → 2026-12-23 86（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ed9a841d089b` · [字段定义](../../DATASET.md)*
