# wsu2059q/ErisPulse-QvQChat

⭐ 13 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/wsu2059q/ErisPulse-QvQChat) · 个人维护 · 中文 README

**ErisPulse 平台的智能体聊天模块：对话、工具、记忆与定时任务**

以 ErisPulse 模块形式提供的通用智能体：消息经触发与权限检查后由模型结合会话上下文选择工具，工具来自 ErisPulse 模块/扩展与 MCP 服务器；支持派发子智能体处理长任务并回报结果，网页控制台提供运行关系、执行时间线、用量、审计与数据备份。运行需 Python 3.11+、ErisPulse 2.8.0+、一个平台适配器和 OpenAI 兼容模型，通过 PyPI 或 epsdk 安装。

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

- 模型按会话上下文选择工具，工具由 ErisPulse 模块/扩展与 MCP 服务器提供
- 长任务派发给独立会话的子智能体并回报原会话
- 网页控制台提供执行时间线、用量、审计与数据备份
- 长期记忆写入、上下文共享与低 token 行为可单独配置

## 适用场景

- 给 ErisPulse 机器人接入带工具调用的对话能力
- 让机器人长期运行定时任务并保留跨会话记忆
- 用网页控制台观测智能体的执行过程与用量

## 场景标签

`聊天机器人` `多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: ErisPulse 的智能体模块：对话、扩展工具、记忆、后台任务与运行观测。
> L25: 需要 Python 3.11+、ErisPulse 2.8.0+，以及一个平台适配器和 OpenAI 兼容模型。

## 星数曲线

```mermaid
xychart-beta
    title "wsu2059q/ErisPulse-QvQChat 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-04 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0120008c8ce4` · [字段定义](../../DATASET.md)*
