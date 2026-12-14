# Evosif/obsidian-transport

⭐ 3 · C · MIT · 推送 2026-10-29 · [GitHub](https://github.com/Evosif/obsidian-transport) · 个人维护

**面向 LLM 流式流量的 C99 多路复用加密传输库**

自实现的传输层库：无端口、以预共享密钥派生的 capability 标识会话，帧内建加密与认证（X25519 + ChaCha20），单会话内最多 31 条独立流，每流有独立序号、丢包恢复与流控，一条流丢包不阻塞其他流。提供三种载体：共享内存、文件 spool、IP 协议 253 的 rawip。C99 编写，无依赖，git clone 后 make 构建，附 CLI 工具测量 TTFT 与 p50/p99 延迟并与 TCP 对比。README 声明 v1.1 为原型，无 PKI、无路径 MTU 发现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 每流独立序号与丢包恢复，单流丢包不阻塞其他流
- X25519 + ChaCha20 帧级加密认证，无依赖
- 三种载体：共享内存 / 文件 spool / rawip（IP 协议 253）
- obs CLI 测量 TTFT、p50/p99 token 间隔延迟

## 适用场景

- 在同一认证会话内多路传输 LLM token 流与工具调用消息
- 单机上进程间低延迟加密通信（共享内存载体）
- 通过自定义 carrier 在自有介质上运行该传输

## 场景标签

 · 领域:网络/系统基础设施

## 证据(README 行号)

> L3: **A portless, capability-addressed transport for latency-sensitive, multiplexed
> L27: Modern workloads — LLM token streams, tool calls, many concurrent conversations
> L54: Requires a C99 compiler and POSIX for the shared-memory/raw-IP carriers


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `9d767594f44e` · [字段定义](../../DATASET.md)*
