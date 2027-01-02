# rociiu/talorys

⭐ 1,515 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/rociiu/talorys) · [官网](https://rociiu.github.io/talorys/) · 个人维护

**部署在自己 Cloudflare 账户里的个人 AI 助手**

运行于用户自有 Cloudflare 账户的开源个人 AI 助手：提供流式聊天、可检视/编辑的持久记忆、任务/笔记/项目管理、基于 Durable Object 定时器的提醒与例行任务；模型使用 Workers AI 上的 @cf/zai-org/glm-4.7-flash，Free 计划即可运行，无需自建服务器与数据库。单用户设计，安装器一条 npx 命令完成部署；Workers AI 不可用或额度耗尽时，任务、笔记、提醒等非 AI 功能仍可使用。可选功能包括 R2 文件库、语义记忆检索、MCP 服务器与网页搜索。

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

- 一条命令部署到用户自有 Cloudflare 账户，单用户、无遥测
- 持久记忆可检视、搜索、编辑、删除，每轮仅发送最相关记忆
- 聊天中破坏性/外部操作前显示审批卡片
- 可接入远程 MCP 服务器与网页搜索（Tavily/Exa/You.com），默认关闭

## 适用场景

- 在个人 Cloudflare 账户中自托管一个私人 AI 助手
- 用自然语言管理任务、笔记与项目并接收定时提醒
- 通过 GitHub、Home Assistant、iOS 快捷指令的 webhook 触发自动化

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L22:  Talorys is a free, open-source personal AI assistant that runs entirely inside
> L106: |**Workers AI**|Chat model (`@cf/zai-org/glm-4.7-flash`)|Yes, daily allocation|

## 星数曲线

```mermaid
xychart-beta
    title "rociiu/talorys 星数(近 18 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1496 --> 1513
    line [1497, 1498, 1500, 1501, 1502, 1503, 1502, 1503, 1505, 1504, 1505, 1506, 1507, 1509, 1510, 1509, 1512, 1512]
```

2026-12-03 1,497 → 2027-01-02 1,512（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f891a2c3e21d` · [字段定义](../../DATASET.md)*
