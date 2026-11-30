# rociiu/talorys

⭐ 1,497 · TypeScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/rociiu/talorys) · [官网](https://rociiu.github.io/talorys/) · 个人维护

**部署在用户自己 Cloudflare 账户的单人 AI 助手**

在用户自己的 Cloudflare 账户内运行的个人 AI 助手，一条 npx 命令完成部署。功能包括流式聊天、可查看编辑的记忆管理、任务/笔记/项目、基于 Durable Object 定时器的提醒与自动化、可选语义召回、远程 MCP 服务器接入和 Tavily/Exa 网页搜索。聊天模型使用 Cloudflare Workers AI 的 GLM 模型，数据存于账户内的 SQLite Durable Object，无遥测代码。免费套餐额度用尽时 AI 功能暂停，其余功能仍可用。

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

- 一条 npx 命令部署到用户自己的 Cloudflare 账户，无开发者运营的服务器
- 记忆可查看、编辑、删除，且随时间变化时可确认为历史事实
-  Workers AI 免费额度用尽后聊天暂停但其余功能继续工作
- 设置面板内一键导出/导入 JSON 备份

## 适用场景

- 在不依赖第三方托管服务的前提下运行私人 AI 助手
- 通过对话创建任务、计划目标并接收定时提醒
- 接入远程 MCP 服务器扩展助手的可用工具

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Talorys is a free, open-source personal AI assistant that runs entirely inside
> L78: |Workers AI|Chat model (`@cf/zai-org/glm-4.7-flash`)|Yes, daily allocation|

## 星数曲线

```mermaid
xychart-beta
    title "rociiu/talorys 星数(近 21 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-30"]
    y-axis "stars" 1372 --> 1508
    line [1393, 1407, 1417, 1424, 1430, 1431, 1383, 1455, 1460, 1463, 1465, 1468, 1469, 1470, 1473, 1475, 1477, 1481, 1486, 1493, 1497]
```

2026-10-28 1,393 → 2026-11-30 1,497（+104）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-23 · 置信度 high · 依据 README sha `48dcae741d2c` · [字段定义](../../DATASET.md)*
