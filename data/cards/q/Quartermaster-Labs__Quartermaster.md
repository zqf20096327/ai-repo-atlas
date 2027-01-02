# Quartermaster-Labs/Quartermaster

⭐ 104 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Quartermaster-Labs/Quartermaster) · [官网](https://quartermasterlabs.dev) · 个人维护

**本地多模型推理管理器：按 VRAM 自动算参数并热切换**

在自有 GPU 上运行聊天、图像、视频、语音、音乐模型的服务器程序：读取模型文件、测量空闲 VRAM，自动计算 context、GPU 层数与 KV cache 等启动参数，并在请求间热切换模型。所有模型通过一个 OpenAI/Anthropic 兼容 API 暴露，底层调用 llama.cpp、vLLM 等既有推理引擎。提供家庭多账户聊天界面、沙盒化代码执行、SSH 终端与跨机器控制面板，支持 Windows/Linux/macOS 与 NVIDIA/AMD/Intel GPU，MIT 许可，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动计算每个模型的启动参数并按 VRAM 匹配
- 多模型热切换，长对话 KV cache 在切换后保留
- 一个 OpenAI/Anthropic 兼容 API 指向全部模型
- 安装包、Docker、源码三种获取方式

## 适用场景

- 在一块固定 VRAM 的显卡上轮换运行多个本地模型
- 给家里的多账户提供私有聊天、图像与语音生成
- 把本地模型接入 Open WebUI、Cline 等现有客户端

## 场景标签

`推理引擎` `图像生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L34: - **All your models behind one API.** OpenAI and Anthropic compatible. The `model` in a request picks the
> L46: (llama.cpp, stable-diffusion.cpp, whisper.cpp, audio.cpp, Strata, vLLM, or any server that speaks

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `9395f6536db7` · [字段定义](../../DATASET.md)*
