# shpitdev/sketchi

⭐ 14 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/shpitdev/sketchi) · [官网](https://sketchi.app) · 个人维护

**从一句话描述生成可编辑 Excalidraw 图表并带 PNG 导出的工具**

Sketchi 将文字描述或规范文件解析为类型化图表，经确定性布局转换为真实 Excalidraw 元素并存储，附带 PNG 导出。支持流程图、思维导图、时序图、甘特图、ER 图等十余种图表类型。提供 CLI（无需账号或 API key）、公共 MCP 服务器（供 Codex、Claude Code、Antigravity、OpenCode 等调用）和浏览器端 playground。除 CLI 外各应用为 Cloudflare Worker，开发需 Node/pnpm（经 mise 固定版本），部分应用需 Cloudflare 账号凭据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型输出经类型化解析、验证与确定性布局后再转 Excalidraw 元素
- 支持十余种图表类型，`sketchi docs TYPE` 打印字段与示例
- 公共 MCP 服务器供 Codex、Claude Code、Antigravity、OpenCode 使用
- 生成无需账号或 API key，编辑与导出可离线

## 适用场景

- 用一句话把系统架构描述转成带产品 logo 的可编辑图表
- 让编码 Agent 通过 MCP 直接产出架构图
- 导出 PNG 用于文档或评审

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L19: writes. A model's answer is never the drawing: it is parsed into a typed
> L41: **Agents.** Codex, Claude Code, Antigravity and OpenCode draw through the public
> L62: |`packages/cloudflare`|the AI Gateway binding adapter, the Jev Workers AI adapter and the stateless MCP host Studio

## 星数曲线

```mermaid
xychart-beta
    title "shpitdev/sketchi 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 12 --> 15
    line [13, 14, 14]
```

2026-12-04 13 → 2027-01-02 14（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `342f5999812c` · [字段定义](../../DATASET.md)*
