# Quartermaster-Labs/Quartermaster

⭐ 104 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Quartermaster-Labs/Quartermaster) · [官网](https://quartermasterlabs.dev) · 个人维护

**家用 GPU 本地模型管理器：自动算参数并按需换载模型**

在自有电脑上运行 AI 模型的本地程序：扫描模型文件夹并读取 GGUF 架构信息，按空闲 VRAM 计算上下文长度、GPU 层数、KV cache 等启动参数，按请求自动加载与卸载模型，并在所有模型前提供统一的 OpenAI 与 Anthropic 兼容 API。附带多人账户的家庭聊天应用（网页搜索、图像、视频、语音、音乐、转写）、应用生成功能与多机互联；支持 Windows/Linux/macOS 与 NVIDIA/AMD/Intel GPU，MIT 许可，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 GGUF 架构自动计算 VRAM/RAM 分配与启动参数，加载前可视化预览
- OpenAI 与 Anthropic 兼容 API 统一暴露全部本地模型，按需加载与卸载
- KV cache 落盘使模型切换后长对话可快速恢复
- 家庭聊天应用含图像/视频/语音/音乐/3D/转写等多种模型房间

## 适用场景

- 在一台 GPU 电脑上统一管理全家使用的本地模型
- 把本地模型接入 Open WebUI、Cline、Claude Code 等已有工具
- 无 GPU 的笔记本调用家中台式机上的模型
- 无头服务器上通过终端或 SSH 管理模型服务

## 场景标签

`推理引擎` `图像生成` `语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L26: Quartermaster runs AI models on your own computer. Point it at your models folder: it works out what
> L30: - **For your tools:** one OpenAI- and Anthropic-compatible API in front of every model you have.
> L37: (llama.cpp, stable-diffusion.cpp, whisper.cpp, audio.cpp, Strata, vLLM, or any server that speaks

## 星数曲线

```mermaid
xychart-beta
    title "Quartermaster-Labs/Quartermaster 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-13", "2026-12-16", "2026-12-21", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 30 --> 102
    line [36, 37, 38, 39, 40, 44, 60, 66, 84, 92, 96, 96]
```

2026-12-04 36 → 2027-01-02 96（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `bcffeb3401df` · [字段定义](../../DATASET.md)*
