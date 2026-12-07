# alpertarhan/pi-smart-compact

⭐ 40 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/alpertarhan/pi-smart-compact) · [官网](https://www.npmjs.com/package/pi-smart-compact) · 个人维护

**为 Pi Coding Agent 提供上下文清理、压缩校验与会话记忆的扩展**

Smart Compact 是 Pi Coding Agent 的上下文管理扩展：归档可恢复的工具输出噪声、将长对话转为经确定性检查的工作摘要、提供检查点/回溯/会话交接等导航操作，以及项目级记忆存储（本地 Mnemopi 或外部 Hindsight 服务器，项目隔离且不自动降级）。运行模式分手动、agent 协助、仅清理与自动四档，默认压缩前需人工审阅。需要 Pi 0.87.1+ 与 Node.js 22.19+，通过 pi install 安装，可选组件（Mnemopi、Bun、resvg-js）需按需单独安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 压缩流程 Extract → Explore → Synthesize → Verify，摘要生成前做缺失事实与无依据声明的确定性检查
- 归档旧输出为检索标记，agent 可再次搜索与读取证据；清理排队至自然回合边界提交
- 检查点、回溯、锚点与会话交接等导航能力，附带发现报告
- 记忆存储可选本地 Mnemopi（默认）或已有 Hindsight 服务器，保存遵循审批策略

## 适用场景

- 长编码会话中在保留证据的前提下缩减上下文占用
- 压缩后仍需回查旧工具输出与决策依据
- 在分支或新会话间携带任务状态进行交接
- 按项目持久化关键事实与未完成工作

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Smart Compact is a context-management extension for
> L8: Pi Coding Agent. It clears recoverable
> L20: pi install npm:pi-smart-compact

## 星数曲线

```mermaid
xychart-beta
    title "alpertarhan/pi-smart-compact 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-16", "2026-12-07"]
    y-axis "stars" 35 --> 41
    line [36, 38, 39, 40, 40]
```

2026-11-07 36 → 2026-12-07 40（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `fc3c5a80812b` · [字段定义](../../DATASET.md)*
