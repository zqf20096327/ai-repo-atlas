# yoloyash/overtchat

⭐ 232 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yoloyash/overtchat) · [官网](https://overtchat.com) · 个人维护

**自托管 AI 聊天服务器，多端客户端连接本地模型与编码 agent**

自托管的聊天应用：连接用户已运行的模型服务（Ollama、vLLM、llama.cpp、SGLang、LM Studio 或任意 OpenAI 兼容服务器），并提供浏览器、macOS/Windows/Linux 桌面、Android/iOS 多端客户端。内置 Parakeet 语音识别与 Kokoro 语音合成的实时语音、SearXNG 网络搜索、无状态离线 Python 代码沙箱，均无需 API key。通过 Host Connector 在工作站或 SSH 主机上运行 Codex、Claude Code 等六个编码 agent 并从任意客户端驱动。账户、聊天与文件存于单个 SQLite 文件，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 Ollama/vLLM/llama.cpp/SGLang/LM Studio 及 OpenAI 兼容服务器
- 捆绑 Parakeet/Kokoro 的实时语音，CPU 即可运行
- 通过 Host Connector 从手机驱动 Codex、Claude Code 等六个编码 agent
- 单 SQLite 文件存储，无厂商账户、无分析埋点，MIT 许可

## 适用场景

- 在自有服务器上为家庭/团队提供多端模型聊天入口
- 从手机或浏览器远程操作工作站上的编码 agent
- 离线语音对话与听写，不依赖云端语音服务
- 让模型对附件表格/PDF 运行 Python 并返回处理结果

## 场景标签

`聊天机器人` `编码 Agent` `语音 Agent` · 领域:编码与开发

## 证据(README 行号)

> L21: OvertChat is a self-hosted chat app for the models you already run. Point it
> L22: at Ollama, vLLM, llama.cpp, SGLang, LM Studio, or any OpenAI-compatible
> L121: and credentials already on that host. OvertChat is the front end: start or

## 星数曲线

```mermaid
xychart-beta
    title "yoloyash/overtchat 星数(近 23 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-28"]
    y-axis "stars" 179 --> 236
    line [183, 192, 195, 202, 204, 207, 210, 212, 216, 217, 219, 222, 221, 222, 223, 224, 225, 226, 228, 229, 231, 232, 232]
```

2026-11-29 183 → 2026-12-28 232（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `f4a74418eb96` · [字段定义](../../DATASET.md)*
