# Reina-Agent/Reina

⭐ 33 · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/Reina-Agent/Reina) · [官网](https://github.com/Reina-Agent/Reina/releases/latest) · 个人维护

**桌面开源 AI Agent：多智能体协作完成本地任务**

开源桌面 AI Agent，围绕本地工作区进行持续对话，理解项目、组织信息并推进多步任务；可将目标分解为子任务 DAG，由协调者驱动多个子代理执行。通过 MCP 服务器与内置市场安装 Skills，模型与 API key 由用户自行配置并存于本地 ~/.reina/，无云端后端。分发形式为 macOS arm64 桌面安装包与 macOS/Linux 单文件 CLI（含终端 UI、脚本模式与编辑器 ACP 模式），支持应用内自动更新；Windows 构建已停止发布。源码可用 npm 构建，需 Node.js >= 24。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体团队模式：协调者将目标分解为子任务 DAG 并驱动执行
- MCP 服务器接入与 Skills 市场，代理可在任务中自行搜索安装新技能
- 自带模型层：用户自配模型与 API key，密钥存于本地不经 UI 层
- 副作用操作需审批确认，每步可见、可暂停、可恢复

## 适用场景

- 在桌面端围绕本地项目持续对话并推进多步任务
- 接入 MCP 服务器并按需安装扩展技能
- 通过 CLI 在终端或脚本中调用代理
- 本地配置自有模型与 API key，不经厂商后端

## 场景标签

`多智能体` `AI 助手` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Reina is an open-source desktop AI agent.** It holds a continuous conversation around your local workspace — unde
> L27: - 🤝 **Multi-agent team mode** — a coordinator agent decomposes a goal into a DAG of subtasks and drives worker agen
> L29: - 🔑 **Bring your own models** — configure any provider you like and switch per session. API keys live in `~/.reina/

## 星数曲线

```mermaid
xychart-beta
    title "Reina-Agent/Reina 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-24 33 → 2026-12-23 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e8a6dd37e17f` · [字段定义](../../DATASET.md)*
