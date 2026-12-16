# SystemOrlando/genesis-app

⭐ 3 · NOASSERTION · 推送 2026-12-14 · [GitHub](https://github.com/SystemOrlando/genesis-app) · [官网](https://systemorlando.github.io/genesis-app/) · 组织维护

**给个人用户的桌面执行 Agent：替你操作电脑与服务并保留跨引擎记忆**

Rust 开发的桌面 Agent 应用（Windows/Linux，Beta）：用户以自然语言下达指令，由 Agent 在本机执行——打开程序、整理文件、写文档、操作 Gmail/Drive/GitHub/Notion 等 1000+ 连接器。核心机制：记忆由应用自持而非引擎，切换 OpenCode/Claude/ChatGPT/Gemini 或本地模型后对话线程不断；本地编译器将指令译为英文并压缩为自有 .gqz 格式以降低 token 消耗；按工具粒度设置权限、受保护路径与时段。需 Node.js/uv 作为运行依赖。当前为 Beta 版，Mac 尚未支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记忆由应用自持，切换 AI 引擎或重启后对话线程延续
- 本地编译器将指令转英文并写入 .gqz 紧凑格式以减少 token 消耗
- 1000+ 连接器（含社区共享与任意 GitHub MCP 服务器）
- 多 Agent 并行团队协作与自动审查，权限/路径/时段细粒度控制

## 适用场景

- 让 Agent 整理下载文件夹并按类型归档文件
- 汇总今日邮件并自动在日历中登记交付事项
- 通过连接器操作 GitHub、Notion、Canva 等在线服务
- 在无外网环境下用本地模型执行本机任务

## 场景标签

`GUI 自动化` `AI 助手` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L21: GÉNESIS es un agente de escritorio. No es un chat: le pides algo en palabras normales y **lo hace en tu computadora
> L37: Cada orden corre en un proceso nuevo del motor (OpenCode, Claude, ChatGPT, Gemini o tu modelo local), y ese proceso

## 星数曲线

```mermaid
xychart-beta
    title "SystemOrlando/genesis-app 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-16"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-16 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `4b32ed28a389` · [字段定义](../../DATASET.md)*
