# GamePlayer-1001/DSH-Mobile-Agent-Remote

⭐ 5 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/GamePlayer-1001/DSH-Mobile-Agent-Remote) · [官网](https://dsh.claud.ing) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供手机端控制台的独立插件**

电脑端 npm 插件与手机 App 组成的远程控制方案：在手机上向电脑里的 DeepSeek Harness 发送任务、查看进度、接收通知、审批 Agent 操作并管理会话。插件在电脑上运行带访问口令的 HTTP 服务（默认仅局域网），可选端到端加密中继与推送通道（Server酱/ntfy/Bark），长期记忆默认关闭。手机 App 不在本仓库，需从应用商店或官网获取；代码 MIT 许可，名称与图标素材保留所有权利。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 手机远程派活、看进度、收通知、审批 Agent 操作
- 带访问口令的 HTTP 服务，默认仅局域网可访问
- 可选端到端加密中继与 Server酱/nty/Bark 推送通道
- 手机沙盒小工具箱（计算器、记账等），支持自行编写投稿

## 适用场景

- 人不在电脑前给电脑上的 Agent 派任务并跟进进度
- 远程审批 Agent 的敏感操作
- 在手机上管理多个 DSH 会话

## 场景标签

 · 领域:Agent 基础设施/移动端工具

## 证据(README 行号)

> L3: **DeepSeek Harness 的独立手机端工具** —— 在手机上给电脑里的 Agent 派活、看进度、收通知、审批操作。
> L16: - **一句话价值 / What it does:** 装上后，电脑上的 DeepSeek Harness 多出一个手机控制台，人不在电脑前也能发消息派活、看进度、收通知、审批决策、管理会话。 / Adds a phone con
> L27:  - 插件在电脑上开一个带访问口令的 HTTP 服务（默认只服务局域网），可读写本机 DSH 会话、模型与权限配置；口令泄露等于交出远程操作权。 / The plugin runs a token-protected HTTP s

## 星数曲线

```mermaid
xychart-beta
    title "GamePlayer-1001/DSH-Mobile-Agent-Remote 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-24", "2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-21 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1ca009e904f2` · [字段定义](../../DATASET.md)*
