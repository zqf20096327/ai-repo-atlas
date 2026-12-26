# khromalabs/ainara

⭐ 35 · Python · LGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/khromalabs/ainara) · [官网](https://ainara.app) · 组织维护

**本地优先的 AI 伴侣/Agent 编排框架：对话、技能与调度**

由客户端-服务器架构组成的模块化 AI 集成平台：Electron 桌面前端、REST API 服务器（技能系统、MCP 兼容）、Python 桥接层（持久记忆、STT/TTS、加密密钥库）与 Agent 编排服务器（DAG 计划与定时执行）。交互数据留在本地，技能与 LLM 提供方可在运行时热切换，技能可本地或远程（MCP）。需 Python 3.12 与 Node.js ≥ 18，从源码启动，首启动有图形配置向导；内置股票、搜索、文件查找、剪贴板等技能，支持用户自写技能与第三方 Nexus Apps（Solana 签名验证）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四组件架构：Electron 前端 + 技能 API 服务器 + Python 桥 + Agent 编排服务器
- 客户端侧 LLM 提供方热切换，本地或远程模型均可
- GREEN Memory 持久记忆与 Sentinel 定时 Agent 编排模式
- Nexus Apps 经 Solana 密钥签名、链上身份校验、哈希验证原子更新

## 适用场景

- 在桌面端通过自然语言与技能协作完成日常任务
- 本地运行 AI 伴侣并保持数据私有
- 用 Sentinel 模式定时执行多 Agent 计划
- 为框架编写 Python 自定义技能

## 场景标签

`AI 助手` `Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L12: **Ainara is an AI assistant, but not only an assistant. It's an AI companion, but not only an AI companion. It's no
> L14: Ainara is a modular AI integration platform that reimagines human-computer interaction through natural conversation
> L45: Ainara follows a client-server architecture with four components:

## 星数曲线

```mermaid
xychart-beta
    title "khromalabs/ainara 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-22", "2026-12-26"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-11-27 34 → 2026-12-26 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cdfc9ccf2c15` · [字段定义](../../DATASET.md)*
