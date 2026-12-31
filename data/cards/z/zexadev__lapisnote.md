# zexadev/lapisnote

⭐ 17 · TypeScript · AGPL-3.0 · 推送 2026-11-03 · [GitHub](https://github.com/zexadev/lapisnote) · [官网](https://jdnotes.zexa.cc/) · 个人维护 · 中文 README

**面向个人用户的本地优先三端笔记应用，内置 AI 助手与 MCP 服务**

基于 Tauri 2 的本地优先笔记应用，Windows/Android/iOS 三端同一套功能。核心机制：本地 SQLite 存储、局域网 mDNS 发现 + 跨网 P2P 加密同步（基于 iroh，配对码防中间人、冲突保留双份）；内置 AI 助手支持配置多平台 API 来源，提供内联改写、侧边栏对话、AI 读写笔记；启动时自动在本地提供 HTTP MCP Server 并注册到多个 AI 编程工具。限制：iOS 为未签名 IPA 需自签且未真机验收，2.0 起改为 AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 MCP Server（127.0.0.1:19230），提供 6 个笔记读写工具并自动注册到 Claude Code/Cursor/Windsurf 等
- AI 助手支持多来源配置与切换，含内联改写（Ctrl+J）、侧边栏对话、自动标题
- 局域网 mDNS 发现 + 跨网 P2P 加密直连，首次配对码与冲突副本机制
- 本地 SQLite 存储，断网可用，支持同步包离线搬运

## 适用场景

- 在无中心服务器的条件下多设备同步个人笔记
- 让 Claude Code 等 AI 工具直接读写本地笔记库
- 在笔记中选中文本让 AI 就地改写或续写

## 场景标签

`AI 助手` `知识库管理` · 领域:对话与助手

## 证据(README 行号)

> L31: **Lapis**（GitHub 仓库 `lapisnote`，前身 JDNotes）是一款本地优先的笔记应用（Tauri 2 构建），桌面与手机同一套功能。支持局域网 + 跨网 P2P 加密多设备同步，AI 可经 MCP 直接读
> L43: |🤖|**AI 赋能**|多平台 AI 助手，支持 DeepSeek / Claude / Gemini / Ollama|
> L91: - **内置 HTTP MCP Server** — Lapis 启动时自动提供服务（`127.0.0.1:19230`）

## 星数曲线

```mermaid
xychart-beta
    title "zexadev/lapisnote 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-18", "2026-12-31"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-02 16 → 2026-12-31 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c1bc2c9efa3d` · [字段定义](../../DATASET.md)*
