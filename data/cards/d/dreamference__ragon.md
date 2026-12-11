# dreamference/ragon

⭐ 42 · Python · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/dreamference/ragon) · 组织维护

**在本机 DGX Spark 等硬件上全本地运行的编码 agent**

面向想在自有硬件上运行编码 agent 的开发者：提供终端 agent、聊天助手与桌面应用，模型在本地节点运行，代码不出本机，无遥测与按 token 计费。安装脚本一次完成节点配置、模型下载（约 20 GB）与服务启动；客户端可装在 Linux/macOS/Windows 笔记本上通过局域网连接节点。带 egress 审计与 air-gap 模式、262K 上下文、任务队列在独立 git 分支执行。限制：节点端硬件要求高（64–128 GB 统一内存），32 GiB 主机仅能运行客户端。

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

- 支持 DGX Spark、Apple silicon Mac、AMD Ryzen AI Max 等 4 类节点平台
- `ragon-admin audit egress` 用 strace 验证无外联，`/airgapped on` 提供空网络命名空间
- Night Shift 与 RFC 5545 定时自动化，任务在独立 git 分支运行
- 兼容 Claude Code / Gemini CLI / OpenClaw 等已有 skills

## 适用场景

- 在隔离/合规环境下处理不允许上传的代码
- 夜间排队批量重构与依赖升级任务
- 团队内多台设备共享一个本地模型节点

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: Ragon is an open-source coding agent that runs entirely on a desk-side NVIDIA DGX Spark (or a compatible machine), w
> L7: **A fully local alternative to cloud coding agents.** A coding agent, a chat assistant and a desktop
> L177: |**`ragon`, the terminal agent**|Reads your repository, runs commands and tests, edits code, and asks before anyth

## 星数曲线

```mermaid
xychart-beta
    title "dreamference/ragon 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-03", "2026-12-10", "2026-12-11"]
    y-axis "stars" 0 --> 45
    line [3, 4, 41, 42, 42]
```

2026-11-20 3 → 2026-12-11 42（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `4f657106abde` · [字段定义](../../DATASET.md)*
