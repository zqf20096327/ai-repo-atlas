# mps233/La-pluma

⭐ 21 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mps233/La-pluma) · 个人维护 · 中文 README

**明日方舟自托管自动化控制台，支持 AI 助手经 MCP 接管操作**

纯 Go 常驻 Worker 直连 MaaCore 的《明日方舟》自托管自动化控制台，提供 macOS/iOS 原生客户端与 Web/PWA。自动化能力覆盖理智作战、基建、公招、肉鸽、干员养成与专精模组，支持定时触发与断点续跑，内置 WebRTC 实时预览与 Telegram 远程指令。AI 侧提供语义化 Agent API、零依赖 MCP Server（/api/mcp + stdio 桥接）与 Skill 技能包，40 个动作带安全注解、dryRun 预演与幂等控制，供 Claude Code 等外部 Agent 接管日常与刷图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Go 直连 MaaCore，无需安装 maa-cli
- MCP Server 与 Agent API 共享 40 个带安全注解的语义化动作，支持 dryRun 预演与 Idempotency-Key 幂等
- 多端共享：macOS/iOS SwiftUI 原生客户端与 React Web/PWA，内置一键自动更新
- Pion WebRTC + scrcpy 低延迟实时预览，Telegram Bot 远程指令

## 适用场景

- 自托管服务器上定时托管明日方舟日常与刷图
- 通过 Claude Code 等 AI 助手用自然语言控制游戏自动化
- 在 iOS 或网页端远程查看模拟器实时画面并操作

## 场景标签

 · 领域:游戏/自动化工具

## 证据(README 行号)

> L21: La Pluma 是一个自托管的《明日方舟》自动化控制台，使用纯 Go 常驻 Worker 直连原生 `MaaCore`（无需安装 `maa-cli`），提供 macOS 原生客户端、Web / PWA 与 iOS 原生客户端，所
> L33: - **AI 原生接入（MCP · Skill · Agent API）** — `/api/agent` 与 `/api/mcp` 共享 40 个带安全注解的语义化动作，支持 `dryRun` 预演、`Idempotency-K
> L7:  《明日方舟》自托管自动化控制台（macOS 原生桌面端 · Web / PWA · iOS 原生客户端 · MCP / Skill）。

## 星数曲线

```mermaid
xychart-beta
    title "mps233/La-pluma 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-31 21 → 2027-01-01 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `119cf493cffc` · [字段定义](../../DATASET.md)*
