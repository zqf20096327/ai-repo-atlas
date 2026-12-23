# dreamference/ragon

⭐ 42 · Python · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/dreamference/ragon) · 组织维护

**本地全离线编码智能体引擎：在自己硬件上运行 Codex 兼容 Agent**

开源 Codex fork，包含终端编码智能体、聊天助手与桌面应用，模型在自有节点上推理运行，支持 DGX Spark、Apple silicon Mac（M5 Max/M5 Pro）与 AMD Ryzen AI Max 作为模型节点，其他设备通过客户端连接。关键机制：262K token 上下文、speculative decoding 草稿-校验加速、paged KV cache、`/airgapped on` 网络隔离与 `audit egress` 出网审计，无遥测、无云账号、无按 token 计费。安装提供一行脚本、dmg/Windows 安装包（unsigned preview）与 VS Code 扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 节点-客户端架构：DGX Spark/Apple silicon/AMD Ryzen AI Max 作模型节点
- 代码不出本机：strace 出网审计命令与 Linux 网络命名空间硬隔离
- Night Shift 定时任务，每个任务独立 git 分支，不自动合并推送
- 支持 Signal/Matrix/Telegram/Discord 等消息入口与 VS Code 扩展

## 适用场景

- 在无法上传代码的场景（客户项目、合规数据）本地运行编码 Agent
- 把 DGX Spark 或 64GB+ 统一内存主机变成家庭/团队 AI 节点
- 睡前排队一批代码修改任务，次日审阅各分支
- 断网环境下使用 AI 编码与文档问答

## 场景标签

`编码 Agent` `文档问答` · 领域:编码与开发

## 证据(README 行号)

> L1: An open-source Codex fork that runs entirely on your DGX Spark, Apple silicon Mac or AMD Ryzen AI Max PC.
> L7: **A fully local alternative to cloud coding agents.** A coding agent, a chat assistant and a desktop
> L78: A **node** runs the model; a **client** connects to a node on your network or over the remote-access overlay (Nodes

## 星数曲线

```mermaid
xychart-beta
    title "dreamference/ragon 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-03", "2026-12-10", "2026-12-23"]
    y-axis "stars" 0 --> 45
    line [3, 4, 41, 42, 42]
```

2026-11-24 3 → 2026-12-23 42（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `5d0809b77aed` · [字段定义](../../DATASET.md)*
