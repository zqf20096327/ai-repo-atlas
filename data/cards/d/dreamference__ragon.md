# dreamference/ragon

⭐ 43 · Rust · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/dreamference/ragon) · 组织维护

**在自有硬件上全离线运行的本地 AI 编码代理引擎**

Ragon 是开源的 Codex 分支，作为本地推理节点加编码代理运行：模型在用户的 DGX Spark、Apple silicon Mac 或 AMD Ryzen AI Max 机器上执行，不依赖云账号。代理可读代码、运行命令与测试、生成仓库内修改并在风险操作前请求确认，提供终端、Web UI、桌面应用、手机消息与局域网客户端五种使用方式，带出站流量审计与 air-gapped 模式。限制：节点硬件要求 64 GB 起步，AMD/Apple 节点仅支持文本与代码输入，AGPL v3+ 许可。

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

- 模型完全在本地运行，无云账号，审计显示 0 条出站连接
- 支持 4 个并发代理会话，paged KV 最多 10 个会话，带 JSON-schema 结构化输出
- Night Shift 定时任务队列与分支级任务审阅
- 提供 VS Code / JetBrains 扩展与桌面应用，diff 审阅与撤销

## 适用场景

- 让代理在本地仓库里追踪 bug、跑测试并生成修改
- 在无法连接外网（air-gapped）环境中使用编码代理
- 在局域网内多台电脑共用一台本地节点上的模型

## 场景标签

`编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L1: An open-source Codex fork that runs entirely on your DGX Spark, Apple silicon Mac or AMD Ryzen AI Max PC.
> L71: Ask Ragon to trace a bug, run the tests and show the diff. The model and your checkout stay on your machine.
> L133: ragon reads your code, runs commands and tests, and makes changes in your repository, asking before anything risky

## 星数曲线

```mermaid
xychart-beta
    title "dreamference/ragon 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-10", "2026-12-27"]
    y-axis "stars" 1 --> 46
    line [4, 41, 42, 43]
```

2026-11-28 4 → 2026-12-27 43（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `4ab31abae655` · [字段定义](../../DATASET.md)*
