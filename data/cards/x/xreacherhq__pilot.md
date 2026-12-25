# xreacherhq/pilot

⭐ 4 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/xreacherhq/pilot) · [官网](https://xreacher.com/pilot) · 组织维护

**终端里的外贸/销售获客 AI agent：找线索、写文案、跑外联活动**

以 CLI（xr/xreacher）形式运行在终端的 AI agent，用于 outbound 与线索开发：根据自然语言指令查找线索、撰写文案并执行 X/LinkedIn/Telegram/邮件外联活动。CLI 与 agent 核心（MIT，基于 Pi agent toolkit）开源，但线索数据、发送引擎与活动管理在闭源云侧；登录后终端成为云端 Pilot 的窗口，云端可通过本地桥接读写文件、执行 shell 命令并按围栏规则限制敏感操作。支持用自有模型 key 本地运行，GPT 模型不支持。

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

- 自然语言驱动的外联活动：找线索、写文案、执行发送
- MIT 开源 CLI 与 agent 核心，基于 Pi agent toolkit
- 本地桥接围栏：路径解析限制、密钥文件拒读、危险命令可选确认
- 支持自有模型 key 本地运行（ANTHROPIC_API_KEY/OPENROUTER_API_KEY），17 个通用技能包

## 适用场景

- 让 agent 在终端里查找并发私信目标客户
- 用自有模型 key 在本地跑线索搜索与文案生成
- 托管自己的代码沙箱服务（sandboxd）

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: Pilot finds the leads, writes the copy, builds the campaign and runs it. The CLI is `xr` (or `xreacher`). It is buil
> L55: - the agent core in `src/core/`, the code the Xreacher cloud imports from this package to run Pilot (`docs/core.md`
> L63: - what plugs into the core: Pilot's cloud tools and prompts, the rules for what needs your yes, where chats are sto

## 星数曲线

```mermaid
xychart-beta
    title "xreacherhq/pilot 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-17 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `82ab9d7287fb` · [字段定义](../../DATASET.md)*
