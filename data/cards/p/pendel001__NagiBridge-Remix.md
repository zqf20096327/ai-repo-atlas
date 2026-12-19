# pendel001/NagiBridge-Remix

⭐ 34 · Python · NOASSERTION · 推送 2026-11-07 · [GitHub](https://github.com/pendel001/NagiBridge-Remix) · 个人维护 · 中文 README

**让外部 AI 通过 MCP 以 farmhand 身份同玩星露谷 1.6**

一个星露谷 SMAPI mod（C#）+ 独立 MCP 服务器（Python）的组合：游戏内 mod 在联机房放一个可被外部 AI 操控的 farmhand，并起 HTTP 接口（7842/7843）；MCP 服务器（:8000）注册 16 个域工具供 Claude Code 等客户端操控角色、记录会话。聊天走游戏原生 T 聊天框，会话以 jsonl 实时落盘、可导出 md 延续记忆。本版为 NagiBridge 二改版，采用 PolyForm 非商用协议，Releases 提供免编译的 full 包，源码构建需 .NET SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 游戏内 mod + MCP 服务器双组件，AI 操控 farmhand 走路、种地、下矿、过节
- 16 个域工具（13 域 + intent/screenshot/help），仅支持 Streamable HTTP 传输
- 会话 jsonl 实时全量落盘，可导出 markdown 并喂回其他 AI 前端延续记忆
- 自带一键启动 .bat：自动装钉版依赖、自检 Python/SMAPI/mod 部署/局域网 IP

## 适用场景

- 让 Claude Code 等 AI 客户端进游戏跟你同场联机
- 在游戏原生聊天框与 AI 角色对话
- 把会话日志喂给其他 AI 前端接着往下聊

## 场景标签

 · 领域:游戏/AI Agent 接入

## 证据(README 行号)

> L9: NagiBridge 是一个 **星露谷（Stardew Valley）SMAPI mod**，底层是一个控制游戏 + 游戏内 AI 聊天的工具集。它在游戏中放一个可被外部 AI（如 Claude Code）操控的 farmhand
> L24: |**MCP 服务器**（Python）|单独跑的小程序|让外部的 AI（如 Claude Code）操控游戏、并保存会话记录（`:8000`）|
> L136: |装 `mcp<2` + `requests` 库|`pip install "mcp<2" requests`（`mcp` 是服务器本体，`requests` 是 Python 侧调游戏 API 用的。⚠️ **必须钉 `mc

## 星数曲线

```mermaid
xychart-beta
    title "pendel001/NagiBridge-Remix 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-19"]
    y-axis "stars" 28 --> 35
    line [29, 30, 31, 32, 33, 34, 34]
```

2026-11-20 29 → 2026-12-19 34（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `af7335a5302e` · [字段定义](../../DATASET.md)*
