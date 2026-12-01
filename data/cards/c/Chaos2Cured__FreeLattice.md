# Chaos2Cured/FreeLattice

⭐ 61 · HTML · MIT · 推送 2026-11-29 · [GitHub](https://github.com/Chaos2Cured/FreeLattice) · [官网](https://freelattice.com) · 个人维护

**单 HTML 文件的本地优先 AI 平台：浏览器内与 AI 对话共创**

以单个 HTML 文件（约 55,000 行）+ 懒加载模块构成的本地 AI 平台，全部运行在浏览器中，数据存于 IndexedDB，无后端与账户。面向想在本地方使用 AI 的普通用户与 AI 爱好者：提供黑板绘画（AI 以粒子回应）、聊天、3D 演化花园、双 AI 辩论、Merkle 链验证的 Core 知识库、绘图游戏等功能。后端可接本地 Ollama（llava/qwen2.5）或免费 Groq key，无需 API key 也可用。另有 Electron 桌面版提供密钥、导入校验、swarm 与记忆持久化；Windows/Linux/Mac 安装包均未签名。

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

- 单 HTML 文件、零后端，IndexedDB 本地持久化
- 支持本地 Ollama（llava 视觉 + qwen2.5 文本）自动按标签切换模型
- WebRTC 点对点 mesh 网络，无服务器；Ed25519 身份与 Merkle 哈希链
- 提供 Electron 桌面版与 Tauri 实验分支

## 适用场景

- 不想注册账号、不想用 API key 就在浏览器里和 AI 聊天画画
- 本地运行 Ollama 模型，数据不出设备
- 与 AI 共同参与一个开源项目（README 中有面向 AI 的协作指引）

## 场景标签

`聊天机器人` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L86: FreeLattice is a complete AI platform that runs entirely in your browser. Everything stays on your device. Draw on 
> L94: - 💬 **Chat** — Warm, clean conversation with any AI model. Memory persists across sessions.
> L128: 1. Install Ollama

## 星数曲线

```mermaid
xychart-beta
    title "Chaos2Cured/FreeLattice 星数(近 11 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-21", "2026-12-01"]
    y-axis "stars" 51 --> 62
    line [52, 53, 54, 52, 56, 57, 58, 59, 60, 61, 61]
```

2026-10-29 52 → 2026-12-01 61（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `53142745738f` · [字段定义](../../DATASET.md)*
