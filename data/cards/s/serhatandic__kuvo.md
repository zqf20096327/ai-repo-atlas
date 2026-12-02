# serhatandic/kuvo

⭐ 77 · Rust · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/serhatandic/kuvo) · [官网](https://kuvo.run/code) · 个人维护

**macOS 原生 coding agent 桌面端：给 bot 命名派活，任意模型运行**

以未修改的 opencode 为引擎的 macOS 原生桌面应用（GPUI/Rust），把 coding agent 会话按项目管理，附 Git 变更审查面板与文件/终端/浏览器侧栏。核心机制是 bot：具名、专职、可自定调度唤醒、群聊协作，可部署到自有 Mac/Linux 服务器在桌面关闭时持续运行。引擎以官方签名二进制下载并校验，后台 box 常驻。要求 Apple silicon 与 macOS 26+，未接受外部 PR，采用 PolyForm Noncommercial 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 引擎为官方签名的 opencode 二进制，下载时校验 checksum 与代码签名
- 具名 bot 支持记忆、定时唤醒、群聊，可自托管到自有服务器
- agent 可操控侧栏浏览器打开页面、点击、输入、滚动
- 通过 agents bridge 并行运行 Claude Code、Codex、Cursor、Grok 等

## 适用场景

- 给项目配常驻 bot 盯构建状态或发晨会摘要
- 在原生 macOS 界面里用已有订阅或 API key 驱动编码 agent
- SSH 接入另一台 Mac/Linux 机器远程管理其会话与 bot

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: Kuvo Code is a native macOS harness for coding agents that works with any
> L73: - **The engine is opencode itself**: the official, signed `@opencode/cli`

## 星数曲线

```mermaid
xychart-beta
    title "serhatandic/kuvo 星数(近 5 点)"
    x-axis ["2026-11-14", "2026-11-18", "2026-11-20", "2026-11-28", "2026-12-02"]
    y-axis "stars" 73 --> 78
    line [74, 75, 76, 77, 77]
```

2026-11-14 74 → 2026-12-02 77（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5f814efeac0a` · [字段定义](../../DATASET.md)*
