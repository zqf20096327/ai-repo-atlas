# yazinsai/localgpt

⭐ 70 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/yazinsai/localgpt) · 个人维护

**iOS/Android 客户端：连接自托管模型服务器进行本地 LLM 对话**

移动端聊天应用，连接运行在用户自己电脑上的模型服务器（Ollama、llama.cpp、LM Studio、vLLM 等 OpenAI 兼容服务）。安装方式：iOS 经 TestFlight 或 Xcode 源码构建，Android 提供签名 APK；电脑端下载 gateway 后用 Python 3.9+ 运行 install.sh，通过扫码 QR 或配对链接连接，也可直接填服务器 URL。支持语音对话、PDF 摘要、视觉模型问答、聊天记录搜索与私密聊天；密钥存于系统安全存储。MIT 许可，内置字体为 SIL OFL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫码 QR 或服务器 URL 连接自托管模型服务器
- 支持 Ollama、llama.cpp、LM Studio、vLLM 及其他 OpenAI 兼容服务
- 语音对话、PDF 摘要、视觉模型问答
- API key 存于 iOS Keychain / Android 安全存储，支持一次性配对码

## 适用场景

- 在自己手机上访问家里电脑运行的本地大模型
- 隐私场景下替代云端聊天应用进行日常对话
- 用视觉模型问照片、用模型总结 PDF 文件

## 场景标签

`聊天机器人` `文档问答` `多模态` · 领域:对话与助手

## 证据(README 行号)

> L18: If you already use **Ollama, llama.cpp, LM Studio, or vLLM**, you're ready to connect. Other OpenAI-compatible serv
> L27: 2. **On your computer**, start your model server and load a model. Download the gateway and unzip it. Open a termin

## 星数曲线

```mermaid
xychart-beta
    title "yazinsai/localgpt 星数(近 10 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 43 --> 72
    line [45, 50, 53, 56, 61, 65, 67, 69, 70, 70]
```

2026-12-18 45 → 2027-01-02 70（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `fcd9638f0aa6` · [字段定义](../../DATASET.md)*
