# yegetables/basalt-ui

⭐ 4 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/yegetables/basalt-ui) · 个人维护 · 中文 README

**本地 LLM 的 GPU 渲染桌面客户端：运行、下载、监控与 OpenAI 兼容网关**

纯 Rust + GPUI 编写的 Windows 桌面应用，通过 Basalt 推理引擎运行本地模型，无需 WebView/Electron，以便携压缩包或 MSI 安装包分发。内置模型中心（搜索 HF Mirror/Hugging Face/ModelScope、断点续传、SHA-256 校验）、硬件与显存探测、固定本地 OpenAI Chat 端点（127.0.0.1:15554/v1，SSE 流式）、网关监控页与多会话聊天界面。引擎 30 分钟闲置自动卸载（可配置）；Basalt 为首选引擎，通过 Engine trait 为 llama.cpp 等其他引擎预留扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 固定本地 OpenAI Chat 端点（/v1/models 与 /v1/chat/completions，SSE 流式）
- Model Hub 支持 HF Mirror/Hugging Face/ModelScope 搜索与后台断点续传、SHA-256 校验
- 硬件与 VRAM 探测、预下载 fit 检查
- 纯 Rust + GPUI 便携包，profile/ 与 data/ 跨升级保留

## 适用场景

- 在 Windows 上以便携方式运行本地 LLM 并用内置界面对话
- 把 Cherry Studio、Chatbox、Open WebUI 或 IDE 插件接到本地模型端点
- 下载并管理 Hugging Face/ModelScope 模型文件
- 监控本地推理网关的请求与解码速度

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: **Basalt UI** is a native, GPU-rendered desktop application for running local LLMs, powered primarily by the Basalt
> L21: - **One fixed local OpenAI Chat endpoint**: Exposes `http://127.0.0.1:15554/v1` (`/v1/models` and `/v1/chat/complet

## 星数曲线

```mermaid
xychart-beta
    title "yegetables/basalt-ui 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `60ec950b7166` · [字段定义](../../DATASET.md)*
