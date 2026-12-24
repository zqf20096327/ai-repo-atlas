# alexeyvolkoff/direct

⭐ 4 · JavaScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/alexeyvolkoff/direct) · [官网](https://disk.direct) · 个人维护

**自托管个人云与本地 AI 助手，P2P WebRTC 直连**

Monorepo 形式的自托管个人云平台，由 C++/Qt 存储节点（文件、媒体、终端）、Python AI 助手节点（FastAPI + ChromaDB 多模态 RAG、InsightFace 识别、MCP 工具、可插拔 LLM 引擎、ComfyUI 创作工作台）和 Svelte Web 客户端组成。移动端经 WebRTC P2P 直连家中节点，无需端口转发或第三方云；网关仅做协调。提供 App Store/Google Play 应用、文档站点与 docker-compose 网关部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ChromaDB 多模态 RAG 与 InsightFace 人脸识别的本地 AI 节点
- 可插拔 LLM 引擎：Ollama、Strata MoE、RKLLAMA、OpenAI 兼容接口
- WebRTC DataChannel P2P 直连，无端口转发/VPN/第三方云存储
- DID 无密码配对（GunDB SEA 密钥）与移动端照片自动同步

## 适用场景

- 把家中 PC/NAS 变成手机可直连的私有存储与相册备份节点
- 在本地 LLM 上对自己的文件夹做私有 RAG 问答
- 从外部经 P2P 调用家中 GPU 跑图像/视频生成

## 场景标签

`AI 助手` `RAG` `图像生成` `视频生成` · 领域:对话与助手

## 证据(README 行号)

> L3: > Self-hosted personal cloud and sovereign AI assistant over a direct P2P WebRTC data plane.
> L50: |`ai/`|**AI Assistant Node (Python)**|FastAPI service (`127.0.0.1:4000`), ChromaDB multimodal RAG, InsightFace reco

## 星数曲线

```mermaid
xychart-beta
    title "alexeyvolkoff/direct 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-13", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-09 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `e3143b26ea3c` · [字段定义](../../DATASET.md)*
