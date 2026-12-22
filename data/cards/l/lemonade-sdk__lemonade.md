# lemonade-sdk/lemonade

⭐ 6,503 · C++ · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/lemonade-sdk/lemonade) · [官网](https://lemonade-server.ai/) · 组织维护

**本地 AI 服务器：在自有 GPU/NPU 上发现并运行 LLM 等模型**

Lemonade 提供两种形态：Lemonade Server 以 OpenAI、Anthropic、Ollama 兼容 API 的形式在本地 NPU/GPU 上服务模型，可接入数百款应用；Embeddable Lemonade 是可打包进自有应用的可移植二进制。支持文本生成、语音识别、TTS、音频、图像与 3D 生成等多模态，模型格式覆盖 GGUF/FLM/ONNX，可从 Hugging Face 或 ModelScope 拉取。提供 CLI（run/pull/alias/backends 等）、Model Manager、主备别名切换与实验性云卸载路由，支持 Windows/Linux/macOS/Docker 安装，由 AMD 赞助的社区项目维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 OpenAI/Anthropic/Ollama 兼容 API 在本地 GPU/NPU 上服务模型
- 支持 GGUF、FLM、ONNX 格式模型，覆盖文本/语音/图像/3D 生成
- CLI 提供模型别名管理与主备即时切换
- Embeddable 二进制可嵌入自有应用，无安装器与遥测

## 适用场景

- 在自己的 Ryzen AI/Radeon 电脑上运行本地大模型对话
- 把本地模型接入 Open WebUI、Dify、Claude Code 等现有应用
- 为桌面应用打包一套自动适配硬件的本地 AI 运行时
- 在本地与云端 OpenAI 兼容服务商之间做混合路由

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L24: Lemonade is the local AI server that gives you the same capabilities as cloud APIs, except 100% free and private. U
> L28: * **Lemonade Server** installs a service you can connect to hundreds of great apps using standard OpenAI, Anthropic
> L437: You can use any OpenAI-compatible client library by configuring it to use `http://localhost:13305/v1` as the base 

## 星数曲线

```mermaid
xychart-beta
    title "lemonade-sdk/lemonade 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 6244 --> 6526
    line [6267, 6269, 6277, 6287, 6293, 6294, 6299, 6308, 6317, 6326, 6338, 6349, 6361, 6376, 6396, 6406, 6420, 6436, 6444, 6452, 6454, 6473, 6480, 6493, 6503]
```

2026-11-23 6,267 → 2026-12-22 6,503（+236）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `ec36716ca6b5` · [字段定义](../../DATASET.md)*
