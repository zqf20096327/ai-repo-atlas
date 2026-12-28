# bitnautlabs/jucee

⭐ 112 · C · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/bitnautlabs/jucee) · [官网](https://jucee.ai) · 组织维护

**把多台 Mac 组成集群运行大模型本地推理的工具**

面向 Apple Silicon Mac 的本地 AI 推理运行时：将 2 到 8 台配置不同的 Mac 组成集群，按各自内存与速度切分模型，支持 Tensor、Pipeline 和 Co-Prefill 并行方式，可运行最大 1.1T 参数的开放权重模型，模型超出内存时用 SSD 流式加载。内置 C/Metal 引擎与投机解码，对外提供 OpenAI 与 Anthropic 兼容 API 及内置聊天界面。要求 macOS 15 以上、最低 64 GB 内存，51-583 GiB 磁盘空间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 2-8 台不同规格 Mac 的 Tensor/Pipeline/Co-Prefill 集群切分
- Thunderbolt 5 RDMA 或常规网络互联，自动配置端口
- 节点休眠或线缆断开时在剩余 Mac 上继续运行
- 提供 OpenAI 与 Anthropic 兼容 API、内置聊天与 omp 编码 agent

## 适用场景

- 在多台 Apple Silicon Mac 上运行单机装不下的开源模型
- 为 Claude Code、Codex 等客户端提供本地 API 端点
- 不联网分析、本地私有部署大模型对话

## 场景标签

`推理引擎` `聊天机器人` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7:  The easiest way to cluster your Macs for local AI. Add a Mac in a few clicks, then run huge open-weight models on o
> L28: - **Works with your tools.** OpenAI and Anthropic APIs for Claude Code, Codex and any compatible client, plus a bui
> L46: 4. **Connect your tools** to `http://localhost:47291/v1` (or `http://jucee.local:47291/v1` from another device). An

## 星数曲线

```mermaid
xychart-beta
    title "bitnautlabs/jucee 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-19", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 0 --> 122
    line [5, 7, 10, 11, 12, 13, 58, 112, 112]
```

2026-12-04 5 → 2026-12-28 112（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `49fbbf2026f1` · [字段定义](../../DATASET.md)*
