# dixiatielu/Qiuyue

⭐ 10 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/dixiatielu/Qiuyue) · [官网](https://qiuyue-os.vercel.app) · 个人维护 · 中文 README

**托管单一数字生命的操作系统：跨平台注意力与长期记忆**

以 TypeScript/Node 实现的数字生命操作系统运行时：内核维护单一 Agent 的统一注意力流与基于证据的长期记忆，外部事件经 App 层接入同一事件流，由驻留体自主决定回应或保持沉默；身份与人格通过 persona.md 定义，数据库与 App 在 config.json 配置。运行需要支持图像输入的模型凭证；管理面通过进程隔离的 WebUI、TUI 与本地 CLI 控制，与聊天通道分离。默认自主运行关闭，需手动开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨平台共享单一身份、长期记忆与持续状态
- 单一注意力流：各 App 事件汇入一个事件流，自主决定回应/行动/沉默
- 可插拔 App 生态：5 个内置系统 App，含 chat/媒体/MCP 桥接包与权限受限的 App SDK
- 进程隔离的管理壳：WebUI、TUI、CLI，支持备份与溯源式记忆编辑

## 适用场景

- 在 QQ/Discord/Telegram 等平台托管同一个有记忆的 AI 角色
- 让 AI 驻留体在空闲时浏览、绘画、安排休息等自主活动
- 通过本地 WebUI/CLI 管理运行时与编辑记忆

## 场景标签

`Agent 记忆` `聊天机器人` · 领域:Agent 开发

## 证据(README 行号)

> L8:  A Digital Life Operating System.
> L21: **Qiuyue OS** is the operating-system runtime; the **digital life (Agent)** defined in `persona.md` is the resident
> L24: - **Single stream of attention:** Events from every connected App flow into one stream, letting the resident decide

## 星数曲线

```mermaid
xychart-beta
    title "dixiatielu/Qiuyue 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-23"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-17 10 → 2026-12-23 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `6db97d3acb15` · [字段定义](../../DATASET.md)*
