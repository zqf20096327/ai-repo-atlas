# prabanta-dev/janas

⭐ 840 · C · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/prabanta-dev/janas) · 个人维护

**纯 C 本地 LLM 推理引擎：RAM 装不下的 MoE 模型也能跑**

以 C 编写、除 C 标准库外无依赖的 AI 工具族：janas-LLM 引擎在启动模型时测量本机内存/CPU/GPU/NPU 并自动选择执行方式；模型超过 RAM 时专家从 NVMe SSD 流式读取（O_DIRECT），放得下则整体加载加速。附终端聊天 janas-chat、提供 OpenAI/Ollama/Anthropic 兼容 API 的 janas-server、模型下载与基准工具、若干 MCP 服务，以及独立桌面应用 Brebus。提供 Linux/Windows/macOS 二进制包，也可源码构建。作者声明测试硬件覆盖有限，新版本每周多次发布，C API 与命令行仍在变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- MoE 模型大于 RAM 时专家从 NVMe 流式读取，保持运行
- 自动测量本机 CPU/GPU（Vulkan）/Intel NPU 并按测量结果分配负载
- janas-server 提供兼容 OpenAI、Ollama、Anthropic 的 HTTP API 与代码补全、embeddings、语音转文本
- 附 MCP 服务（文档/文件/网页/地图等）与 C/FreeBASIC/Node.js 库

## 适用场景

- 在 32 GB 内存的笔记本上运行 48 GB 的 Qwen3-Next MoE 模型
- 为编辑器和其他程序提供本地 OpenAI 兼容推理服务
- 用 janas-bench 测量并分享本机推理性能报告
- 通过 Brebus 在本机聊天并检索自己的 PDF/Office 文档

## 场景标签

`推理引擎` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L27: Janas is a family of tools for artificial intelligence, written in C with no dependencies beyond the C library, by 
> L31: ### Janas-LLM, the engine
> L54: The model behind an HTTP API that follows OpenAI's, Ollama's and Anthropic's (Claude Code), for editors and other p

## 星数曲线

```mermaid
xychart-beta
    title "prabanta-dev/janas 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 749 --> 848
    line [757, 759, 760, 761, 762, 764, 774, 780, 782, 783, 785, 792, 796, 797, 800, 801, 805, 807, 812, 815, 816, 821, 825, 832, 840]
```

2026-12-03 757 → 2027-01-01 840（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `da7aa8744216` · [字段定义](../../DATASET.md)*
