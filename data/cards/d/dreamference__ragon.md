# dreamference/ragon

⭐ 41 · Python · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/dreamference/ragon) · 组织维护

**在自有 DGX Spark 上完全本地运行的编码 Agent**

开源编码 Agent，包含终端 Agent、聊天助手与桌面应用，模型在用户自己的 NVIDIA DGX Spark 或兼容机器上本地运行，无云端、无账号、无按 token 计费。关键机制：通过 strace 级 egress 审计命令列出会话期间全部网络连接，`/airgapped on` 借助 Linux 网络命名空间（macOS 用沙箱）强制断网；内置 Night Shift 夜间任务队列、SearXNG 本地搜索、代码索引，模型为 DGX Spark 专调的 NVFP4 格式 Qwen3.8-27B（262K 上下文）。需 DGX OS 7、Docker 与 NVIDIA Container Toolkit；AGPL v3 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- egress 审计命令列出会话全部网络连接，可验证零外发
- /airgapped on 通过内核网络命名空间强制隔离
- Night Shift 夜间任务队列，每任务独立 git 分支
- 同一模型服务器可驱动 Cline、Continue、OpenHands

## 适用场景

- 在离线/内网环境下处理不允许上传的代码
- 夜间排队批量任务，早上审查生成的分支
- 为团队提供无 token 费用、无速率限制的本地编码助手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: Ragon is an open-source coding agent that runs entirely on a desk-side NVIDIA DGX Spark (or a compatible machine), w
> L7: **A fully local alternative to cloud coding agents.** A coding agent, a chat assistant and a desktop
> L207: Ragon serves one model, chosen and tuned for the DGX Spark: **Qwen3.8-27B** in NVIDIA's 4-bit NVFP4

## 星数曲线

```mermaid
xychart-beta
    title "dreamference/ragon 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-03", "2026-12-07"]
    y-axis "stars" 0 --> 44
    line [3, 4, 41, 41]
```

2026-11-20 3 → 2026-12-07 41（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `70017feed9b1` · [字段定义](../../DATASET.md)*
