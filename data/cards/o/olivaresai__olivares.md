# olivaresai/olivares

⭐ 26 · Go · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/olivaresai/olivares) · [官网](https://olivares.ai) · 组织维护 · 中文 README

**自托管 AI 编码代理控制台：浏览器统一运行多种官方代理**

在自有 Linux 服务器上运行官方 AI 编码代理（Claude Code、Codex、Cursor CLI 等）与本地模型，用户通过浏览器使用，桌面无需安装。提供浏览器内会话管理、终端与文件/Git 集成、内核级会话隔离、审批与紧急停止、Ed25519 签名的哈希链审计记录及四点拒绝关闭式动作检查。支持用户自有账号登录或服务器端统一配置 provider 密钥，密钥留在服务器不下发。社区版 AGPL-3.0 无人数限制，另有 Engineer/Business 付费版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器内启动/跟随/恢复代理会话，笔记本关闭后会话在服务器继续运行
- 密钥留在服务器，每个会话获得独立令牌
- 内核级会话隔离与 Ed25519 签名审计记录（olivares audit verify）
- 每日自动备份并每周测试恢复，本地用户无席位限制

## 适用场景

- 团队在自托管服务器上集中管理多种 AI 编码代理
- 需要代理操作审计与密钥不出服务器的合规场景
- 统一管理自有 GPU 上的本地模型供代理调用

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L6: Run the official AI coding agents and your local models on a Linux server you own, for one builder, an engineering t
> L101: Each tool is its vendor's own program, unmodified, from its vendor or the ACP Registry. It signs in with each pers
> L18: This repository is **Olivares AI Community**: the open-source server, engine and web console. It is free under AGPL

## 星数曲线

```mermaid
xychart-beta
    title "olivaresai/olivares 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-12", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 21 --> 27
    line [22, 23, 24, 25, 26, 26]
```

2026-11-26 22 → 2026-12-25 26（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4b6df9fd27d2` · [字段定义](../../DATASET.md)*
