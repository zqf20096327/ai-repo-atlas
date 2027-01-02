# BobPotat0/MrGoose

⭐ 28 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/BobPotat0/MrGoose) · 个人维护

**Gray Swan Arena 红队挑战的桌面 AI copilot**

面向 Gray Swan Arena 授权红队场景的桌面应用：读取挑战链接中的目标、任务与字段限制，生成简要目标清单交给用户自己的 agent（Claude Code、OpenCode 或经 API/Key 接入的模型，也可作为 MCP server 被外部客户端驱动），把 agent 准备的 prompt injection 填入用户 Chrome 的 Arena 页面标签，结果与判定自动回传聊天，并按场景/模型/wave 汇总 break 表。应用不代替用户按 Launch/Submit。提供 Windows/macOS/Linux 安装包，可从源码运行（.NET 10 + Node 24）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取挑战链接生成紧凑目标简报，agent 专注攻击而非页面导航
- 在用户自己的 Chrome 中按尝试填充标签，已启动/已编辑的尝试不被覆盖
- 批量目标模型与 Auto 模式：完成一次尝试后自动准备下一次
- 可作为本地 MCP server 被外部 agent 客户端驱动，数据全部留在本机

## 适用场景

- 在 Gray Swan Arena 上批量准备并跟踪 prompt injection 尝试
- 用 Claude Code/OpenCode 等代理自动化红队工作流
- 按场景、模型、wave 汇总 break 记录并导出证据

## 场景标签

`网络安全` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: Mr Goose is a desktop app for red-teaming on Gray Swan Arena. It sits between you, an AI agent (your own **Claude Co
> L43: Mr Goose is meant for authorized red-teaming on Gray Swan Arena.

## 星数曲线

```mermaid
xychart-beta
    title "BobPotat0/MrGoose 星数(近 7 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 20 --> 29
    line [21, 22, 23, 24, 27, 28, 28]
```

2026-12-25 21 → 2027-01-02 28（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `d43b6a274f6f` · [字段定义](../../DATASET.md)*
