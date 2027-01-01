# yuseferi/token-defrag

⭐ 31 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/yuseferi/token-defrag) · [官网](https://github.com/yuseferi/token-defrag) · 个人维护

**压缩编码 agent 工具输出的 CLI，减少发给模型的重复上下文**

TokenDefrag 是一个本地运行的命令行与桌面工具，在编码 agent（Claude Code、OpenCode、Pi、Codex CLI）把工具输出发给模型前将其缩短：折叠重复行、保留诊断信息，原文保存到本地以供恢复。支持 shadow 模式（只估算不改写）与 live 模式（实验性改写）；通过 Claude 原生 hook、OpenCode 插件、CLI proxy 与 Pi 扩展接入。无遥测、无额外模型调用；Codex CLI 仅支持估算。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 shadow 估算与 live 改写两种模式，live 模式 opt-in
- 通过原生 Claude hook、OpenCode 插件、CLI proxy、Pi 扩展接入
- 本地运行，无遥测、无额外模型调用，原文本地保存可恢复
- 读取本地 Claude Code、OpenCode、Codex CLI、Pi 历史做 token 节省估算

## 适用场景

- 编码 agent 处理大量重复日志时减少 prompt token 消耗
- 先运行估算模式查看可能节省的 token 再决定是否启用改写
- 不希望工具输出离开本机的本地化上下文压缩

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: TokenDefrag shortens noisy tool output before your coding agent sends it to the model.
> L32: Start in **shadow mode** to leave tool results unchanged. Choose **live mode** to shorten them.
> L37: |Claude Code CLI or Claude Desktop|`tokendefrag claude install-hooks`|`tokendefrag claude install-hooks --live`|

## 星数曲线

```mermaid
xychart-beta
    title "yuseferi/token-defrag 星数(近 9 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 19 --> 32
    line [21, 20, 22, 23, 24, 29, 30, 31, 31]
```

2026-12-03 21 → 2027-01-01 31（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d6e7fc098feb` · [字段定义](../../DATASET.md)*
