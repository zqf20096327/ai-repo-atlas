# cluster1900/apexo-code

⭐ 18 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/cluster1900/apexo-code) · 个人维护 · 中文 README

**开源通用编码 agent：TUI/桌面双界面接入多家模型**

Apexo 是一个通用编码 agent，由单一本地 agent runtime 同时驱动终端 TUI 与 Electron 桌面应用。提供自主目标迭代（/goal）、多会话工作流、后台任务与子 agent 编排、跨会话持久记忆、OS 级命令沙箱（macOS seatbelt/Linux bubblewrap）、生命周期钩子等功能。通过 OAuth 设备码或 API key 连接模型，全部请求在本地直连供应商；npm 安装预编译二进制，覆盖 macOS/Windows/Linux 五个目标。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /goal 自主目标：定义验证标准后 agent 迭代至完成或超预算
- /sandbox 提供 OS 级命令沙箱（seatbelt/bubblewrap）
- 本地 OAuth 复用 Antigravity CLI（agy）登录与 xAI 设备码流程
- TUI 与桌面应用共享同一本地服务器与会话历史

## 适用场景

- 在终端里用自然语言让 agent 完成编码任务
- 为自托管 vLLM/Ollama 端点配置编码 agent
- 用后台子 agent 与定时循环任务并行处理工作流
- 需要命令沙箱安全管控 agent shell 执行的场景

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: Apexo is a **general-purpose coding agent** with a unified terminal UI (TUI) and Electron desktop app powered by a 
> L15: Rather than being tied to a single model vendor or acting as a thin wrapper, Apexo provides its own deeply engineer

## 星数曲线

```mermaid
xychart-beta
    title "cluster1900/apexo-code 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-04", "2026-12-06", "2026-12-07", "2026-12-16", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 0 --> 331
    line [303, 292, 287, 262, 263, 54, 55, 23, 18]
```

2026-11-26 303 → 2026-12-25 18（-285）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `c7bfdec98143` · [字段定义](../../DATASET.md)*
