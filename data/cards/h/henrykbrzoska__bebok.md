# henrykbrzoska/bebok

⭐ 17 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/henrykbrzoska/bebok) · 个人维护

**本地优先的无头 AI 编码 agent 引擎加 Angular/Tauri 桌面客户端**

Bebok 由 Rust 无头引擎（axum + tokio，HTTP + SSE + WebSocket）承担会话、工具、权限、子代理与配置，客户端以 Tauri 2 桌面应用或浏览器方式连接引擎，全部在本地运行。聊天界面折叠工具调用、显示安全级别与上下文用量；内置 Git 全套操作、PTY 终端、子代理编排与监督、浏览器自动化工具、前端自主验证门禁、CLI 代理后端（Claude Code 等）与 MCP 工具桥。模型目录来自 vendored models.dev 快照，提供 token/成本统计与自动更新。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无头 Rust 引擎 + Angular 20 zoneless 客户端 + Tauri 2 桌面 shell 架构
- 子代理编排：fleet 委派、并发上限、watchdog 重启与任务状态跟踪
- 权限引擎：工具安全分级、globset 规则（allow/deny/ask）、路径守卫与 capability token
- 内置 Git/PTY/浏览器 CDP/全文代码索引（tantivy）与 AST 结构搜索

## 适用场景

- 在本地桌面环境用多个 LLM 提供商驱动编码代理修改代码
- 通过子代理与调度任务批量或定时执行项目内代理任务
- 用权限规则与安全分级约束代理的文件与命令操作
- 让代理自主启动前端依赖、截图并验证页面后给出 PASS/FAIL 报告

## 场景标签

`编码 Agent` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Bebok is a local-first AI coding agent. A headless Rust engine (axum + tokio,
> L68: ### Agents & verification
> L126: ### Providers & models

## 星数曲线

```mermaid
xychart-beta
    title "henrykbrzoska/bebok 星数(近 6 点)"
    x-axis ["2026-12-07", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-19", "2026-12-21"]
    y-axis "stars" 9 --> 18
    line [10, 12, 14, 16, 17, 17]
```

2026-12-07 10 → 2026-12-21 17（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `cce062eb9fd9` · [字段定义](../../DATASET.md)*
