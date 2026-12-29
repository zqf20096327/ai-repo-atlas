# Desert-Ant-Labs/desert-ant-cli

⭐ 87 · Swift · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Desert-Ant-Labs/desert-ant-cli) · [官网](https://desertant.com) · 组织维护

**本地运行开源 LLM 与音频/视觉模型的终端 CLI 工具**

一个 macOS/Linux/Windows 命令行工具，用于在设备上运行开放权重语言模型及音频、文本、视觉专用模型：提供终端聊天、离线 Web Chat（带文件夹编辑与 diff 审批）、OpenAI/Anthropic 格式本地 API 服务、MCP 服务器与基准测试。权重一次下载、数据不出设备；安装脚本自动检测硬件并匹配模型。生产环境使用其云端模型需 API key。Linux 需 glibc 2.35 与 libcurl。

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

- 本地运行 9 个开放权重模型（Metal/CUDA/Vulkan/CPU 后端）
- 专用模型命令：Voz 转录、Redact 脱敏、Eye 图像打分打标、clips 切片
- 本地 API 服务器提供 OpenAI/Anthropic 路由与 MCP 服务器（stdio）
- 离线 Web Chat 带分栏编辑、diff 预览与逐次审批；Web 访问默认关闭

## 适用场景

- 在终端与本地模型聊天并运行基准测试对比硬件表现
- 离线转录音频、切出带字幕的精彩片段
- 通过 MCP 把本地专用模型接入 Claude Code 等编码代理
- 在无网络环境下对本地文件夹做模型辅助编辑

## 场景标签

`模型网关` `模型评测` `图像视频处理` · 领域:Agent 开发

## 证据(README 行号)

> L7: Run open-weight language models and specialized models for audio, text, and vision from the terminal with Desert Ant
> L179: `da mcp` runs a local Model Context Protocol server over stdio so Claude Code, Pi, Cursor, and Codex can call ever
> L201: desertant runs nine curated open-weight models on device with Metal, CUDA, Vulkan, and CPU kernels: `qwen4-35b-a3b

## 星数曲线

```mermaid
xychart-beta
    title "Desert-Ant-Labs/desert-ant-cli 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-27", "2026-12-29"]
    y-axis "stars" 82 --> 88
    line [83, 86, 87, 87]
```

2026-12-21 83 → 2026-12-29 87（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `acf4cef4f570` · [字段定义](../../DATASET.md)*
