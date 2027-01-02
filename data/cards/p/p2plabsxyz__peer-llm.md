# p2plabsxyz/peer-llm

⭐ 13 · JavaScript · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/p2plabsxyz/peer-llm) · [官网](https://peersky.p2plabs.xyz/blog/pool-your-devices/) · 组织维护

**把多台设备的内存与算力组成 P2P 网格，共同运行本地 LLM**

用 Node.js 实现的点对点本地模型运行时：将笔记本、桌面机、手机等自有设备组成加密 mesh，模型能放进单台设备时单机运行，放不下时经 llama.cpp 的 RPC 后端按层拆分到多台设备执行。设备通过 Hyperswarm holepunching 或局域网 mdns 直连，无账号、无中间服务器。提供 CLI 聊天界面、SDK（core/node/web/agent）与 OpenAI 兼容本地 API（端口 11435），支持模型拉取、调度、掉线续答、图片读取与生成；语音在 PeerSky 应用中，本产品不支持视频与 embeddings。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多设备按层拆分运行单个大模型，经加密隧道传递
- OpenAI 与 Ollama 兼容 API（127.0.0.1:11435）供 VS Code、Open WebUI 等应用接入
- 设备掉线时从断点续答；公共 mesh 默认关闭
- 首启下载固定的 llama.cpp b12063 构建并校验 SHA-256

## 适用场景

- 在没有云端的前提下跨手机、电脑运行本地大模型
- 家庭局域网内离线使用 AI 聊天与图片生成
- 给已使用 Ollama/OpenAI API 的本地应用接入自建设备网格

## 场景标签

`聊天机器人` `推理引擎` `图像生成` · 领域:对话与助手

## 证据(README 行号)

> L3: Your laptop, desktop and phone each have some memory. peer-llm joins them
> L105: 6. **Work with your apps.** Each device serves an OpenAI and Ollama
> L126: |`@p2plabs/peer-llm`|The core: the mesh, the scheduler and the protocol. It runs in Node and in Bare, which is how

## 星数曲线

```mermaid
xychart-beta
    title "p2plabsxyz/peer-llm 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 14
    line [4, 5, 6, 7, 8, 10, 12, 13, 13]
```

2026-12-13 4 → 2027-01-02 13（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7f1d25486a6b` · [字段定义](../../DATASET.md)*
