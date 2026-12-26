# konic-labs/kubic

⭐ 34 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/konic-labs/kubic) · [官网](https://konic.io) · 组织维护

**面向团队与企业的终端编程 Agent CLI**

Kubic 是 Konic Labs 开源的编程 Agent，在终端或编辑器（通过 Agent Client Protocol 接入 Zed 等）中运行，可选用多家模型提供商。每次文件变更记录在 journal 中，可用 /undo 回滚（不依赖 git）；风险操作需先经用户批准，bash 可选 Seatbelt/bubblewrap 沙箱隔离；会话可持久化并从任意提示分叉。面向团队额外提供托管策略、审计台账、支出上限与 OIDC。需 Node 22.19+，通过 npm 全局安装，MIT 许可，底层运行在 Pi agent harness 上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每次变更记录 journal，/undo 无需 git 即可回滚
- 风险操作先批准，bash 可选 Seatbelt/bubblewrap 沙箱
- 支持多家模型提供商或自建 endpoint
- 团队功能：托管策略、审计台账、支出上限、OIDC

## 适用场景

- 在终端里让 Agent 读取、编辑代码并运行测试
- 通过 ACP 把 Kubic 接入 Zed 等编辑器作为 Agent
- 企业团队需要对 Agent 操作做审计与支出管控
- 误改后用 /undo 恢复任意一轮变更

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Kubic is Konic's open-source coding agent.** It runs in your terminal, or as the
> L6: agent of your editor, with the model you choose. It records every file change in a
> L52: npm install -g kubic

## 星数曲线

```mermaid
xychart-beta
    title "konic-labs/kubic 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-27 34 → 2026-12-26 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `3f988ff11304` · [字段定义](../../DATASET.md)*
