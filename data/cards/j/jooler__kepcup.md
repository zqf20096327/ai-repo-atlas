# jooler/kepcup

⭐ 17 · TypeScript · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/jooler/kepcup) · [官网](https://kepcup.app) · 组织维护

**给个人/小团队提供本地运行的开源数字员工协作应用**

KepCup 是 Electron 桌面端的开源「数字员工」应用：用户创建多个 AI 员工，分配权限与工作目录，员工之间通过共享消息板、wiki、任务委派协作。核心机制是双循环设计——回复循环与任务循环独立运行，各自调用 LLM；对话历史仅注入少量近况与相关消息以控制上下文。支持本地运行与 NAS/VPS 私有部署两种模式，通过内置 Pi Agent 或 ACP 协议接入 Claude Agent、Codex 等第三方 agent。注意：apps/team-server 团队服务端为闭源商业组件，客户端与共享契约开源（GPL-3.0）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双循环架构：回复循环与独立任务循环各自调用 LLM，任务不阻塞对话
- 通过 ACP 协议接入 Claude Agent / Codex / Cursor / OpenCode 等外部 agent
- 多员工项目团队：共享消息板、wiki、看板与员工间消息协议
- 扩展中心支持 MCP、邮件、Notion/Linear/Cloudflare 连接与签名插件市场

## 适用场景

- 在自己电脑上运行一组数字员工处理日常任务与日程
- 在 NAS/VPS 私有部署团队助手，数据留在自有基础设施
- 让多个不同职责的 AI 员工围绕项目协作与知识共享

## 场景标签

`聊天机器人` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L44: KepCup is an open-source **digital employee** app in multi-employee team form. You create digital employees, give t
> L71: Throughout this flow I have two responsibilities: 1. communicate with you; 2. produce plans and drive task executio
> L109: - [x] LLM provider configuration

## 星数曲线

```mermaid
xychart-beta
    title "jooler/kepcup 星数(近 8 点)"
    x-axis ["2026-10-26", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 18
    line [3, 10, 11, 12, 13, 15, 17, 17]
```

2026-10-26 3 → 2027-01-02 17（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `30089b09dcb9` · [字段定义](../../DATASET.md)*
