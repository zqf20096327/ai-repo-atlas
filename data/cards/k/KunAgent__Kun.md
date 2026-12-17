# KunAgent/Kun

⭐ 6,401 · TypeScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/KunAgent/Kun) · [官网](https://www.kun-agent.com) · 组织维护 · 中文 README

**本地优先的 AI 工作台：集编码、写作、科研与多 Agent 协作于一体**

基于 Electron 的跨平台桌面应用，通过单一本地 HTTP/SSE 运行时（kun serve）支撑 GUI 与终端 TUI。工作区覆盖代码与 Git、文档与 LaTeX 论文、Jupyter/Colab 笔记本、Agent 群聊编排与模型网关。用户自带 API key、订阅或本地模型，支持接入 Claude Code、Codex 等外部编码 Agent，工具调用需逐项审批，数据以 JSONL 与 Markdown 形式留存本地。采用 PolyForm Noncommercial 1.0.0 许可。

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

- 单一本地运行时共享 GUI 与 TUI 的线程、审批与缓存
- 接入多种外部编码 Agent 并通过 MCP 桥共享工具能力
- 本地模型网关复用其他工具的 provider 配置
- Design canvas、LaTeX 项目、Colab 训练监控等一体化工作区

## 适用场景

- 在一个桌面应用里管理项目代码、Git diff 与 Agent 会话
- 用本地 LaTeX 工具链撰写论文并引用 PDF 文献库
- 通过个人 Agent 绑定飞书/微信实现 IM 自动化
- 手机或浏览器远程访问本机桌面

## 场景标签

`AI 助手` `编码 Agent` `多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L25: Kun is a cross-platform desktop app backed by a single local HTTP/SSE runtime (`kun serve`). Instead of splitting c
> L39: - **Models, subscriptions & local gateway**: Bring your own API keys, subscriptions, or local models—covering DeepS
> L45: - **First-class engines**: Kun, Claude Code, Codex, Cursor, Antigravity (ACP), OpenCode, Devin, and Pi.

## 星数曲线

```mermaid
xychart-beta
    title "KunAgent/Kun 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 6379 --> 6404
    line [6381, 6384, 6386, 6383, 6384, 6382, 6383, 6382, 6383, 6384, 6388, 6387, 6385, 6389, 6393, 6397, 6399, 6400, 6399, 6402, 6401]
```

2026-11-18 6,381 → 2026-12-17 6,401（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `e41bdeca0983` · [字段定义](../../DATASET.md)*
