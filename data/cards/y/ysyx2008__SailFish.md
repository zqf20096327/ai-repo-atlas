# ysyx2008/SailFish

⭐ 27 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/ysyx2008/SailFish) · [官网](http://www.sfterm.com) · 个人维护 · 中文 README

**桌面个人秘书智能体：主动联系你、记住你并操作电脑**

基于 Electron 的桌面 AI 智能体，定位为个人秘书而非纯聊天工具：提供任务与 Reach 两种工作入口，支持三层记忆与本地知识库、本地与 SSH 终端执行、浏览器桥接、计算机操作、邮件/日历/Office 文档处理，以及通过微信、钉钉、飞书、企业微信、Slack、Telegram 和网页多渠道主动联系用户。产品不内置模型，需自带 API key（要求 Function Calling），支持本地 Ollama；提供 CLI 无头模式与沙箱隔离；官方仅提供 macOS 与 Windows 包，无 Linux 桌面版；采用 AGPL v3 与商业许可双授权。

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

- 三层记忆 + 本地知识库，文档留在本机按需检索
- 本地/SSH 终端、浏览器桥接与 Computer Use 操作桌面应用
- Awaken + Watch 主动监控并通过多 IM 渠道主动联系用户
- sailfish CLI 无头运行，--sandbox 隔离运行时数据

## 适用场景

- 让 AI 助手代为执行本地命令、读写文件和远程服务器操作
- 通过微信/钉钉等 IM 与同一秘书继续对话并接收主动推送
- 用自然语言生成 Word/Excel/PPT/PDF 办公文档
- 内网或离线环境下配合私有模型与本地 Ollama 使用

## 场景标签

`AI 助手` `GUI 自动化` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L29: SailFish isn't a chatbot waiting for commands. It's a **personal secretary** living on your desktop — with its own 
> L131: SailFish does not ship a model — you bring an API key. Settings include one-click presets; configure several and s
> L187: The desktop app (Electron) and the CLI share one backend. The UI renders; sessions, memory, and tool execution liv

## 星数曲线

```mermaid
xychart-beta
    title "ysyx2008/SailFish 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-23", "2026-12-25"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-26 26 → 2026-12-25 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f15a280e3c51` · [字段定义](../../DATASET.md)*
