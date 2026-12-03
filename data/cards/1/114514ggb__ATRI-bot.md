# 114514ggb/ATRI-bot

⭐ 70 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/114514ggb/ATRI-bot) · [官网](https://xn--jlq249bliy.top/) · 个人维护 · 中文 README

**对接 QQ 群聊的 LLM 机器人，提供记忆、工具调用与 Web 管理**

基于 Python 的 QQ 群聊机器人，通过 NapCat（OneBot v11）对接 QQ，输出 LLM 生成的聊天回复。实现提示词构建、Function Calling 与 MCP 工具调用、结构化 JSON 决策；两级记忆系统结合 pgvector 长期向量记忆与 pgroonga 混合检索。内置 Web 管理面板支持在线聊天与配置编辑，提供 Docker Compose 与 uv/pip 两种部署路径。要求 Python 3.14，仅支持 PostgreSQL 数据库，沙盒代码执行依赖 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两级记忆：短期滑动上下文 + pgvector 长期向量记忆，混合检索 RRF 融合
- 支持 Function Calling、MCP 工具协议与 18 个内置工具
- Web 管理面板：在线编辑配置、浏览器聊天、多会话与附件上传
- 多供应商 Key 池轮询与备用模型自动降级切换

## 适用场景

- 给 QQ 群部署一个有长期记忆和用户画像的聊天机器人
- 学习 LLM Bot 从提示词、工具调用到记忆检索的完整实现
- 在群里通过命令系统管理机器人权限与功能

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L45: 一个基于 **NapCat**（OneBot v11 协议端）对接的 QQ Bot，以群聊场景为核心深度定制
> L34: - **完整的 LLM 聊天全链路**：从提示词构建、Function Calling、MCP 工具调用，到结构化 JSON 决策解析
> L49: 完全自主实现的 LLM 聊天全链路，从输入处理到输出决策全部可控：

## 星数曲线

```mermaid
xychart-beta
    title "114514ggb/ATRI-bot 星数(近 6 点)"
    x-axis ["2026-10-31", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-12-03"]
    y-axis "stars" 65 --> 71
    line [66, 67, 68, 69, 70, 70]
```

2026-10-31 66 → 2026-12-03 70（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3b4d4e83a30c` · [字段定义](../../DATASET.md)*
