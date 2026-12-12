# DHURJATI-JS/deminic-agentic-ai

⭐ 3 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/DHURJATI-JS/deminic-agentic-ai) · 个人维护

**自托管的私人 agentic AI：生活、业务与编码三合一助手**

Deminic 是部署在本地硬件上的自托管 agentic AI 应用，分个人（任务/提醒/日历）、业务（客户/账单/付款提醒）、编码（内置编辑器+漏洞门禁）三种模式。架构上每条消息生成一次嵌入，用 pgvector 最近邻同时驱动工具选择、记忆召回与注入检测；模型调用走降级链：本地网关→Docker 内 Gemma/Qwen 回退模型→仅在任务超限时调用在线模型。需要 Docker Desktop、PostgreSQL+pgvector、Redis、ClamAV；安装脚本自动生成 .env、证书与本地模型。以 MIT 许可发布，声明为实验性软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每条消息单一嵌入同时驱动工具路由、记忆召回与注入检测（pgvector）
- 本地 Gemma/Qwen 优先、在线模型仅在 BEYOND MY LIMITS 时调用的降级链
- 编码模式写入磁盘前经 OSV.dev、ClamAV 与秘密扫描三重检查，多文件改动可整体回滚
- 面向 Meta Quest 3 的沉浸式 VR 主页与局域网内全设备 HTTPS（本地 CA）

## 适用场景

- 在自己电脑上运行私人 AI 助手，安排日程、管理提醒与家庭资料
- 管理小型业务的客户记录、账单与付款提醒
- 在本地进行 AI 辅助编码并扫描依赖漏洞
- 在 Quest 3 或手机上通过局域网访问家庭 AI 助手

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7: Deminic plans your day, guards your memories, runs your business desk and writes code that's scanned before it ever 
> L43: **🧠 Agentic, not just chatty**
> L134: 1. **One embedding per message** drives everything: tool choice, memory recall and injection detection, all by nea

## 星数曲线

```mermaid
xychart-beta
    title "DHURJATI-JS/deminic-agentic-ai 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-12"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-12 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `40bda1adb49c` · [字段定义](../../DATASET.md)*
