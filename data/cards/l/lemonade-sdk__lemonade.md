# lemonade-sdk/lemonade

⭐ 6,510 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/lemonade-sdk/lemonade) · [官网](https://lemonade-server.ai/) · 组织维护

**本地 AI 服务器：让用户在 GPU/NPU 上发现并运行本地 LLM 应用**

以本地服务器形式提供与云 API 对等的能力：Lemonade Server 通过 OpenAI、Anthropic、Ollama 兼容 API 供数百个应用接入，Embeddable Lemonade 则以可嵌入二进制形式打包进应用。支持文本生成、语音识别/合成、音频、图像与 3D 生成等多模态，模型格式覆盖 GGUF、FLM、ONNX，可从 Hugging Face/ModelScope 拉取。提供 CLI（run/pull/alias/backends）、模型别名主备切换与实验性云卸载路由。安装覆盖 Windows/Linux/macOS/Docker/源码，含 iOS/Android 客户端。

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

- 以 OpenAI/Anthropic/Ollama 兼容 API 提供本地推理服务（端口 localhost:13305/v1）
- 支持 GGUF/FLM/ONNX 格式及文本、语音、图像、3D 多模态生成
- CPU/GPU/NPU 多后端引擎矩阵，含 AMD Ryzen AI、Radeon、Strix Halo 优化
- 提供 CLI、模型别名主备切换与实验性 OpenAI 兼容云卸载

## 适用场景

- 在自己的 PC 上以本地方式运行聊天、代码、语音与图像生成模型
- 让 Anyth­ngLLM、Open WebUI、Dify 等应用接入本地模型服务
- 将本地 AI 能力打包嵌入自己的应用程序
- 在 AMD NPU/GPU 设备上运行针对本地硬件优化的推理

## 场景标签

`推理引擎` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L24: Lemonade is the local AI server that gives you the same capabilities as cloud APIs, except 100% free and private. U
> L28: * **Lemonade Server** installs a service you can connect to hundreds of great apps using standard OpenAI, Anthropic
> L31: *This project is built by the community for every PC, with optimizations by AMD engineers to get the most from Ryze
> L463: This is a community project with many maintainers, please see the maintainers list here to see their subject areas

## 星数曲线

```mermaid
xychart-beta
    title "lemonade-sdk/lemonade 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 6243 --> 6534
    line [6267, 6269, 6277, 6287, 6293, 6294, 6299, 6308, 6317, 6326, 6338, 6349, 6361, 6376, 6396, 6406, 6420, 6436, 6444, 6452, 6454, 6473, 6480, 6493, 6503, 6510]
```

2026-11-24 6,267 → 2026-12-23 6,510（+243）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6d71b008f883` · [字段定义](../../DATASET.md)*
