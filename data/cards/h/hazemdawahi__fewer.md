# hazemdawahi/fewer

⭐ 57 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/hazemdawahi/fewer) · 个人维护

**降低 Claude Code token 消耗的 CLI 工具**

以插件/CLI 形式接入 Claude Code 的 token 节省工具：读取用户即将发送的请求、压缩长输出，并将对话细节逐字存入本地记忆供后续读取；执行 /clear 后新会话可从记忆中延续上下文。README 提供 9 项任务的基准数据（86% token 减少）、安装脚本、更新/卸载命令及 fewer tokens/memory/on/off 等 CLI 与聊天内命令。要求已安装 Claude Code，支持 macOS/Linux/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Claude Code 插件或独立脚本两种方式安装接入
- 本地记忆保存对话细节，/clear 后新会话延续上下文
- fewer tokens 命令按消息统计节省量，fewer memory 可查看与删除记忆
- README 附带 9 任务×12 次的基准测试及可复跑材料

## 适用场景

- 长对话开发场景下减少 Claude 订阅额度消耗
- 切换任务时用 /clear 配合 Fewer 延续上下文且降低成本
- 查看每条消息的 token 节省数据

## 场景标签

 · 领域:开发者工具/LLM 成本优化

## 证据(README 行号)

> L24:  Each time Claude replies, it reads your whole chat again. Fewer plugs into Claude Code: it reads ahead what you as
> L56: Works on macOS, Linux and Windows. All you need is Claude Code.

## 星数曲线

```mermaid
xychart-beta
    title "hazemdawahi/fewer 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 6 --> 61
    line [10, 25, 33, 50, 55, 57]
```

2026-12-02 10 → 2026-12-07 57（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `acacb622f4fa` · [字段定义](../../DATASET.md)*
