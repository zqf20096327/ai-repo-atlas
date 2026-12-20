# axcel-blade/Illustrator-MCP

⭐ 6 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/axcel-blade/Illustrator-MCP) · [官网](https://axcel-blade.github.io/Illustrator-MCP/) · 个人维护

**让 Claude Desktop/ChatGPT 通过 MCP 在 Adobe Illustrator 中做设计的服务器**

一个 MCP 服务器（stdio + Streamable HTTP），提供 208 个工具、16 个资源与 17 个 prompt，将自然语言设计需求（海报、logo、品牌、应用界面、落地页等）转为结构化设计计划，并生成可编辑的矢量图稿，随后检查结果、导出预览并进行定向修订。设计引擎含规划器、26 个模板、15 种风格、自动布局、UI 组件与设计校验。通过 COM/AppleScript 桥接本机 Illustrator，需 Windows 10/11 或 macOS 及 Illustrator 2020+；ChatGPT 远程连接已实现本地测试但未对 ChatGPT 验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 208 个工具、16 个资源、17 个 prompt 的 MCP 服务器，支持 stdio 与 HTTP 传输
- 自然语言→结构化设计计划→可编辑矢量图稿的生成与修订流程
- 通过 COM（Windows）与 AppleScript（macOS）桥接本机 Illustrator
- 一行安装脚本自动注册到多个 MCP 客户端

## 适用场景

- 用 Claude Desktop 以对话方式在 Illustrator 里生成海报与 logo
- 生成可后续手动编辑的应用界面与 UI kit 矢量稿
- 批量导出设计预览并做定向修订

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L11: An MCP server that lets AI assistants (Claude Desktop, ChatGPT) design in **Adobe Illustrator**: it turns
> L26: |MCP server (stdio + Streamable HTTP), 208 tools, 16 resources, 17 prompts, background jobs|Implemented, covered by
> L28: |Bridge (queue, timeouts, allowlist, error mapping, COM + AppleScript runners, document pinning)|Implemented; Windo

## 星数曲线

```mermaid
xychart-beta
    title "axcel-blade/Illustrator-MCP 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-15", "2026-12-16", "2026-12-20"]
    y-axis "stars" 2 --> 7
    line [3, 4, 6, 6]
```

2026-12-12 3 → 2026-12-20 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 mid · 依据 README sha `8828e1531058` · [字段定义](../../DATASET.md)*
