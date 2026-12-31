# nwtgck/naidan

⭐ 52 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/nwtgck/naidan) · [官网](https://naidan.pages.dev/) · 个人维护

**浏览器内运行的隐私优先本地 AI 聊天应用**

一个在浏览器中直接运行 AI 的本地优先应用：可通过 WebGPU 在浏览器内运行 GGUF 模型（含 100GB+ 模型）生成文本、图像与语音、转录音频，也可连接 OpenAI 兼容 API 与 Ollama。支持 file:// 协议直接打开 HTML 运行，数据存于浏览器（OPFS/LocalStorage），支持离线使用。提供 standalone zip、自托管静态文件、服务器二进制与在线版四种运行方式，并含 AI Agent 沙箱 shell、消息分支树、跨标签页同步与 URL 参数深度链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内通过 WebGPU 运行 GGUF 模型，无需推理服务器
- 支持 file:// 直接运行，零安装、无后台进程
- 连接 OpenAI 兼容 API（vLLM、LM Studio、llama-server）与 Ollama
- AI Agent 沙箱 shell 与消息分支树对话

## 适用场景

- 在浏览器中本地运行 LLM 进行对话且数据不出设备
- 连接本地 Ollama 或 OpenAI 兼容推理服务器
- 浏览器内生成图像与语音（含参考音频克隆）
- 通过 URL 参数创建自动化快捷聊天入口

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L119: - **On-Device AI**: Generate text, images, and speech on your device, directly in your browser. No inference serve
> L120: - **Broad Compatibility**: Connect to **OpenAI-compatible APIs** (such as vLLM, LM Studio, or llama-server) and **

## 星数曲线

```mermaid
xychart-beta
    title "nwtgck/naidan 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-09", "2026-12-23", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 45 --> 53
    line [46, 47, 48, 50, 51, 52, 52]
```

2026-12-02 46 → 2026-12-31 52（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `41ddfbfa29b5` · [字段定义](../../DATASET.md)*
