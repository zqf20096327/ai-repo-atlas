# yuchen486/targeted-resume

⭐ 3 · JavaScript · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/yuchen486/targeted-resume) · [官网](https://yuchen486.github.io/targeted-resume/) · 个人维护 · 中文 README

**职业经历库技能套件：从对话建档并按岗位生成单页 A4 简历**

以 Agent 技能（SKILL.md）形式提供的职业档案与简历生成套件：从本地对话与项目材料建档到带来源（provenance）的 profile.json，按招聘原帖核对硬性要求后导出纯黑白单页 A4 PDF 与离线 HTML。支持本地多 Agent 通过轻链接与 stdio MCP 共享同一经历库，云端经 docker compose 或 agent-server 提供 REST/OpenAPI 3.1/Streamable HTTP MCP 常驻服务；自进化条目支持原子撤回并留存变更前快照。需 Node.js 22.13+ 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对话/项目建档写入 profile.json，自动记录项目、Harness、模型全称与日期，支持原子撤回
- 配置博查检索后核对招聘原帖（截止日期、考核形式、资格门槛），映射到可核实经历
- 本地多 Agent 纯轻链接互联（~/.agents/skills/）与 stdio MCP 多端并发共享
- 云端 docker compose 或 agent-server 提供 Bearer REST、OpenAPI 3.1 与 Streamable HTTP MCP

## 适用场景

- 根据历史对话和项目建立一份有来源的个人职业档案
- 投递岗位前核对招聘原帖要求，生成一页定制简历
- 多个 AI 编程助手之间共享同一份职业经历库
- 云端常驻 Agent（如 Coze、Dify）通过 MCP 读写个人档案

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L9: 在本地桌面或编程 Agent（**WorkBuddy、Qoder、Codex、Claude Code、Antigravity、Cursor** 等）以及云端常驻的在线 Agent（**Muse、豆包、Dots、Coze、Dify**
> L11: - **边干活边自生长，写歪了一句话撤回**：日常项目落地、发版、写论文、教课、客户交付的真实成果，通过本地对话钩子或 MCP 直接进化写入个人档案 `private/profile.json`，同时自动记录**项目名、Harne
> L58: |**云端常驻与在线连接器**|Muse、豆包桌面端、ChatGPT Dots（Secure MCP Tunnel）、Coze、Dify、ChatGPT Actions|`docker compose up -d` 或 `agen

## 星数曲线

```mermaid
xychart-beta
    title "yuchen486/targeted-resume 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-17 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c4bd1d4d856f` · [字段定义](../../DATASET.md)*
