# willmartAQE/SyndicateAI

⭐ 6 · TypeScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/willmartAQE/SyndicateAI) · [官网](https://willmartaqe.github.io/SyndicateAI/) · 个人维护

**给开发者的本地优先 AI 编码助手，支持分布式闲置算力交换**

基于 Tauri v2、React 18、Rust 与 Ollama 的跨平台桌面应用（macOS/Windows/Linux），开发者写提示词在本地生成代码；可将匿名闲置算力共享给网络换取 SYND Credits。任务拆分为端到端加密（ECDH P-256 + AES-256-GCM）的微任务并在本机重组，协调服务器仅中继密文。支持 Local/Auto/Net/Swarm 四种路由、Deep Loop 迭代、按硬件分层（S/A/B/C）的 P2P 结算。需自行安装 Node.js、Rust、Ollama 等依赖后从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地与分布式（Swarm）两种代码生成路径，微任务端到端加密
- 硬件分层与 SYND Credits 的 P2P 时间换算力结算
- 根据 VRAM/RAM 自动推荐并一键安装 Ollama 编码模型
- 实时 GFLOPS/TFLOPS 基准与仅在线节点的匿名排行榜

## 适用场景

- 在本地运行开源编码模型生成代码
- 共享闲置算力赚取 SYND Credits
- 隐私敏感场景下不向云端发送完整代码库

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: **Syndicate AI** is a cross-platform desktop application (**macOS**, **Windows**, **Linux**) built with **Tauri v2**
> L69: 1. **Streaming Vibe Coding Chat + Deep Loop + Distributed Assembly-Line Swarm**: Write coding prompts and stream co

## 星数曲线

```mermaid
xychart-beta
    title "willmartAQE/SyndicateAI 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-16", "2026-12-18", "2026-12-23"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-05 3 → 2026-12-23 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `c4e2938b7d45` · [字段定义](../../DATASET.md)*
