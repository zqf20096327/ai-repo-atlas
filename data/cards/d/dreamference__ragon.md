# dreamference/ragon

⭐ 43 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/dreamference/ragon) · [官网](https://ragon.dreamference.ai) · 组织维护

**在自有硬件上完全本地运行的编码 Agent（Codex 分支）**

开源的 Codex 分支，将模型推理与编码 Agent 会话完全运行在本地硬件上：支持 NVIDIA DGX Spark、AMD Ryzen AI Max（Windows/Linux）与 Apple silicon Mac 四类节点平台，64 GB 统一内存跑入门节点、128 GB 跑完整节点。提供终端 Agent、Web UI、桌面应用、手机消息与局域网内其他机器作为客户端五种使用方式，配合 VS Code/JetBrains 扩展。内置 egress 审计、air-gapped 模式、Night Shift 任务队列、代码索引与 JSON-schema 结构化输出；不依赖云账号，按 AGPL-3.0+ 授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 DGX Spark、AMD Ryzen AI Max、Apple silicon M5 四类本地节点平台
- egress 审计报告 0 出站连接，air-gapped 模式屏蔽联网工具
- 终端/Web/桌面/手机消息/局域网客户端五种使用入口
- 4 并发流与 paged KV 多会话，Night Shift 定时任务在独立分支运行

## 适用场景

- 在无法连接云端的隔离环境中运行编码 Agent
- 让 AI 在本地仓库中修测试、改代码并逐条审查 diff
- 在局域网内让多台电脑共用一台本地推理节点

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: An open-source Codex fork that runs entirely on your DGX Spark, Apple silicon Mac or AMD Ryzen AI Max PC.
> L131: ## 5 ways to use Ragon
> L198: 64 GB unified memory runs an entry node; 128 GB runs a full node. Physical 32 GB machines are refused at start wit

## 星数曲线

```mermaid
xychart-beta
    title "dreamference/ragon 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-10", "2026-12-27", "2026-12-31"]
    y-axis "stars" 1 --> 46
    line [4, 41, 42, 43, 43]
```

2026-12-01 4 → 2026-12-31 43（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `5509ec617ad4` · [字段定义](../../DATASET.md)*
