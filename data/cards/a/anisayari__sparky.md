# anisayari/sparky

⭐ 67 · Python · MIT · 推送 2026-11-06 · [GitHub](https://github.com/anisayari/sparky) · 个人维护

**Windows 用户的 100% 本地私有 AI 助手：聊天/RAG/图像视频生成**

面向 Windows 10/11（x64/ARM64）的本地 AI 桌面助手，聊天、视觉理解、文档 RAG（带编号引用）、可选联网搜索、图像与带声视频生成、离线语音听写与朗读、代码项目面板、MCP 工具接入与 Computer mode 系统操作（5 级安全级别+审批卡片）。首次启动扫描 GPU/内存/磁盘并推荐适配模型；支持 llama.cpp 本地 GGUF 及可选云端模型（默认关闭）；提供 OpenAI 兼容本地 API。MIT 许可，英法双语界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RAG 文档问答带编号来源引用，本地 multilingual-e5-small 嵌入+关键词检索
- LTX-2.5/Wan 2.2 本地文本/图像生成视频（含同步音轨），FLUX.2 Klein/SDXL 图像生成
- Computer mode 可操作文件与 PowerShell，按聊天设 5 级安全级别与审批卡片
- MCP 服务器接入（Claude Desktop 配置格式）与 OpenAI 兼容本地 API

## 适用场景

- 在完全离线环境下与文档对话并获得引用出处
- 用本地模型生成和编辑图片、生成带声音的短视频
- 让 AI 助手在受控权限下整理文件、执行系统任务
- 通过本地 API 把模型接入 VS Code 扩展或脚本

## 场景标签

`AI 助手` `图像生成` `视频生成` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L5:  Your private AI assistant. 100% local.
> L7: everything runs on your own PC. Nothing is sent to the internet unless you turn it on.
> L82: |📦 **Models**|local GGUF assistants (llama.cpp: CUDA x64 / ARM64, or CPU) · catalog with speed / quality / memory f

## 星数曲线

```mermaid
xychart-beta
    title "anisayari/sparky 星数(近 10 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-21", "2026-11-26", "2026-12-01"]
    y-axis "stars" 60 --> 68
    line [61, 62, 63, 61, 63, 64, 65, 66, 67, 67]
```

2026-10-29 61 → 2026-12-01 67（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `88042c752834` · [字段定义](../../DATASET.md)*
