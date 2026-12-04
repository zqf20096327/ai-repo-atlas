# FFatTiger/hob

⭐ 108 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/FFatTiger/hob) · 个人维护 · 中文 README

**自托管个人助手：后台任务执行、多助手协作、行动前确认**

单用户自托管的个人助手应用：主助手处理即时请求，长任务转为后台 job 并以 job card 展示实时过程；请求按职责转交给专属助手并以 delegation card 追踪；全局与助手级规则决定哪些动作需人工确认，确认后可固化为规则。支持助手群组协作、带前置检查脚本的时间调度、插件市场（GitHub/Cloudflare/Gmail/IMAP 等 MCP 工具与 provider 插件）、知识库、记忆、本地密码库与可选云桌面。单 Node 进程运行，数据集中于 HOB_HOME 目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 后台 job 卡片实时展示执行过程，可中途追加指令或停止
- 规则驱动的确认机制：批准的动作可保存为规则免重复询问
- 插件市场支持 MCP 服务器作为自定义插件接入
- 完成的做法可固化为带版本管理的技能供后续复用

## 适用场景

- 把重复性工作交给后台任务并随时查看进度
- 按自己的审批规则控制助手哪些操作需要确认
- 将多个助手组成团队分工处理较大任务
- 用自带密码库安全地让助手代为登录网站

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: A self-hosted personal assistant. Tell it what you need: it handles small things on the spot,
> L21: - **You talk to assistants.** Each assistant has its own duties, rules, skills and schedules. It handles small requ

## 星数曲线

```mermaid
xychart-beta
    title "FFatTiger/hob 星数(近 19 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-04"]
    y-axis "stars" 37 --> 114
    line [43, 58, 61, 63, 64, 65, 69, 70, 71, 77, 78, 80, 88, 95, 96, 103, 104, 105, 108]
```

2026-11-08 43 → 2026-12-04 108（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `89c6807bdb89` · [字段定义](../../DATASET.md)*
