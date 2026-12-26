# wangzongming/felix

⭐ 3 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/wangzongming/felix) · 个人维护 · 中文 README

**运维值守自动化：飞书告警经 AI 分析后自动开 GitLab MR**

面向运维值班场景的 Node.js CLI 工具：监听飞书群告警消息，按关键词过滤去重后，在本机通过 Cursor SDK 读取本地 git worktree 进行根因分析与修复，自动创建 MR 并将结构化结论（根因、风险、数据影响）回报到群里，人工只需审核合并。核心机制包括群-项目绑定、隔离 worktree 执行、幂等消息处理、SQLite 任务存储与实时运维看板。前提依赖 Node.js ≥22.13、git、glab、lark-cli 与 Cursor API key。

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

- 飞书群告警→本地 AI 分析→GitLab MR 的闭环流程
- 分析在本机进行，仓库不整包上传第三方服务器
- 隔离 git worktree 执行，工作副本不被改动
- 实时运维看板读取 SQLite 真实任务数据

## 适用场景

- 值班时飞书群收到告警后自动完成诊断与修复分支
- 多项目按群绑定，告警自动路由到对应仓库
- 让 AI 只做分析与 MR，人工保留合并决定权

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: The moment a Feishu alert hits the chat, Felix patrols, diagnoses, and starts fixing.
> L32: After an alert lands in the group, Felix uses the **Cursor SDK on your machine** to read a local git worktree, anal
> L45: - **Local analysis, reported results** — the Cursor SDK reads code in a local `main` worktree; Feishu only gets str

## 星数曲线

```mermaid
xychart-beta
    title "wangzongming/felix 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1507d0747071` · [字段定义](../../DATASET.md)*
