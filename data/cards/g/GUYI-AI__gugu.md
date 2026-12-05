# GUYI-AI/gugu

⭐ 415 · TypeScript · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/GUYI-AI/gugu) · [官网](https://gugu.nextmind.space) · 组织维护 · 中文 README

**桌面/Android 客户端：连接本地 agent 与团队成员协作**

桌面与 Android 客户端，用户在自己的机器上运行 Claude Code、Codex 等 agent，与人和 agent 在共享群组中协作：文件编辑实时落盘、个人助理设置提醒、子 agent 分工的项目树、按任务选择引擎与模型（官方模型、API key 或自有账号登录）、市场安装开源 App（Context/Data Lens/Gugu Office 等）、MCP 服务器与远程隧道接入机器。自托管需要配套 gugu-supabase 仓库提供账号、消息同步与权限。许可证为修改版 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 群组内人机共享文件与上下文，agent 编辑直接写入打开的文档
- 主 agent 可启动子 agent，项目树展示分工
- 支持 MCP 服务器、市场 App 及远程隧道/SSH 接入机器
- 按任务选择引擎与模型：官方模型、API key 或自有 Claude Code/Codex 登录

## 适用场景

- 让本地 agent 与团队成员在同一群组中共享上下文并交接工作
- 用个人助理记录请求并设置提醒与日程
- 通过市场 App 让 agent 处理 CSV/SQLite 图表或协作编辑文档
- 自托管 agent 运行时并与多设备同步

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L15: gugu is a desktop and Android client. You run Claude Code, Codex and other agents on your own machines, and work wi
> L35:  </a> Pick an engine and a model for each task: gugu's models, an API key, or your own Claude Code and Codex sign-i
> L40:  </a> Hand a big job to one agent. It starts sub-agents named for their jobs, and the project tree shows who did wh

## 星数曲线

```mermaid
xychart-beta
    title "GUYI-AI/gugu 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 293 --> 426
    line [304, 310, 313, 332, 337, 339, 340, 344, 345, 346, 347, 349, 351, 354, 358, 365, 366, 367, 366, 367, 373, 378, 415]
```

2026-11-08 304 → 2026-12-05 415（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `b2a68e52e9ab` · [字段定义](../../DATASET.md)*
