# LevapVeeskela/lv24-google-agent

⭐ 4 · JavaScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/LevapVeeskela/lv24-google-agent) · 个人维护

**开发者用的 Google AI Mode 网页非官方 CLI 客户端与本地工具循环**

以命令行形式访问 Google AI Mode（udm=50）网页后端的非官方研究原型：无浏览器 ask 流程解析内部 folwr 令牌并抽取回答，chat 提供服务端多轮上下文，agent 实现本地 JSON 工具调用循环（shell/文件/URL），并提供 CDP 驱动真实 Chrome 标签页的后备通道。另以 git 子模块引入官方 Gemini CLI，通过本地网关以登录态网页后端供其运行。限制：依赖 Chrome cookie、无原生 function calling、易受反爬与网页内部标记变更影响，仅限个人研究用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无浏览器 ask：提取 folwr 令牌并解析 AI Mode 回答片段
- 本地工具调用循环（shell/read_file/write_file/list_dir/open_url），副作用需 --yes
- CDP 后备通道驱动真实 Chrome 标签页提取完整回答
- 以 git 子模块引入官方 Gemini CLI，经本地网关恢复其 TUI/工具/MCP

## 适用场景

- 在终端直接向 Google AI Mode 发问并获取回答
- 让模型通过本地工具循环执行 shell 与文件操作
- 为消费级 Google 账号恢复官方 Gemini CLI 的工具与 MCP 能力

## 场景标签

`编码 Agent` `浏览器自动化` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Test bench for a CLI client of **Google AI Mode** (`udm=50`) plus a local
> L18:  Tools: `shell`, `read_file`, `write_file`, `list_dir`, `open_url`.
> L126: emulates tool calls, so the official TUI/tools/MCP work again for consumer

## 星数曲线

```mermaid
xychart-beta
    title "LevapVeeskela/lv24-google-agent 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-18 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `344c3e0168bc` · [字段定义](../../DATASET.md)*
