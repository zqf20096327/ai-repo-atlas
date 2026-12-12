# binbandit/Asher.Ai

⭐ 22 · JavaScript · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/binbandit/Asher.Ai) · 个人维护

**Asher 个人助理的 Node.js API 服务端**

Asher 个人助理的语言处理 API 后端，目标是对齐 Google Home 类产品可提供的指令能力。以 REST 接口、socket（端口 4416）、WebApp 及第三方 Listener 四种方式接收原始文本输入。扩展机制包括 mods（单文件 mod.js 触发词模块）、overloader（无匹配指令时的默认对话 Brain）以及 Listener/Responder（接入 Discord、FB 等平台收发消息，各限启用一个）。通过 npm 安装，部分系统需装 node-gyp 依赖；未启用任何 Listener 时 socket 监听始终开启。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四种接入方式：REST /api/talk、socket 4416 端口、WebApp、第三方应用
- mods 单文件模块机制，放入 mods 目录重启即生效
- Listener/Responder 机制对接 Discord、FB 等平台
- 默认 overloader 充当对话 Brain 处理未匹配输入

## 适用场景

- 自建个人语音/文字助理服务端并接入智能设备
- 为 Discord、FB 等平台编写自定义消息监听与回复
- 编写触发词模块为助理添加新指令

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L12: This is the Node.js API for the Asher personal assistant. Asher is a personal assistant with the aim of matching al
> L14: Asher is modular allowing for the community to add their part to his ever increasing module base.
> L26: Asher allows for any language that can either use sockets or send get requests to interact with him. We just need t

## 星数曲线

```mermaid
xychart-beta
    title "binbandit/Asher.Ai 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-12-10 22 → 2026-12-12 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `0dca2ba44732` · [字段定义](../../DATASET.md)*
