# 0xZKnw/trellis

⭐ 12 · Python · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/0xZKnw/trellis) · [官网](https://trellis.0xzknw.tech/) · 个人维护

**给 Mac/Windows 用户在本地 GPU 上运行 AI 的桌面应用**

Trellis 是 macOS 与 Windows 的桌面本地 AI 应用：按任务组织工作区，支持对话、文件问答、Agent 代码修改与 Review、图片生成与图片转 SVG。模型来源为 Hugging Face 目录或本地 EXL3 文件夹；Apple Silicon 上用 Rust 引擎运行 MLX/Metal，Windows 通过托管环境运行 ExLlamaV3。内置本地服务器可提供 OpenAI Chat Completions、Anthropic Messages 与 Ollama 客户端接口，供编辑器接入。macOS 需 26.2+，Windows AMD 支持经 WSL2 且为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地推理：EXL3 压缩权重直接读取，Mac 用 MLX/Metal，Windows 用 ExLlamaV3
- 内置 OpenAI/Anthropic/Ollama 兼容的本地 API 服务器（默认端口 8000）
- Agent 可修改文件并逐文件 Review，文件/命令/网络权限可分开控制
- Hugging Face 模型目录浏览、断点下载与本地导入；Quantization Studio 可将 Safetensors 转 EXL3

## 适用场景

- 在笔记本上离线对话并让 Agent 修改项目代码
- 给编辑器（Zed、Claude Code 等）接一个本地模型 API
- 把照片转成可编辑的 SVG 矢量路径
- 在没有网络的环境下处理本地 PDF 与文档

## 场景标签

`聊天机器人` `编码 Agent` `推理引擎` `模型量化` · 领域:编码与开发

## 证据(README 行号)

> L9:  Ask about a document, review code changes or connect your editor to a local API.
> L54:  Local server
> L61: Trellis reads EXL3 weights in their compressed form. On Apple Silicon the Rust engine uses Apple MLX and Metal. Win

## 星数曲线

```mermaid
xychart-beta
    title "0xZKnw/trellis 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-19", "2026-12-31"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-16 11 → 2026-12-31 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c2bec30088b5` · [字段定义](../../DATASET.md)*
