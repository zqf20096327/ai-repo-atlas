# anastoyou/openfall

⭐ 6 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/anastoyou/openfall) · [官网](https://anastoyou.github.io/openfall/) · 个人维护

**让 AI 替你操作电脑的开源助手：打字或语音即可，支持手机远程**

一个跨 Windows/macOS/Linux 的桌面 AI 助手应用，通过文本或语音指令驱动 AI 完成打开应用、点击输入、浏览网页、文件管理、改系统设置等任务，并支持从手机端远程操作电脑或直接操作 Android 手机。关键机制：自动发现本机已有 AI（Claude Code / API key / Ollama），无中间服务器，登录不经应用本身；提供任务级确认、撤销文件操作、MCP 工具接入（63 个工具）与 Cloudflare 隧道远程访问。安装包未签名付费证书，首次运行需手动放行并授权辅助功能与屏幕录制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动发现并使用本机已有的 AI（Claude Code / API key / Ollama），无中间服务器
- 63 个工具可通过 MCP 在 Claude Code 等程序中独立使用
- 支持手机远程控制电脑（含 Cloudflare 隧道，无需账号）与 Android 手机本身操作
- 39 种语言语音输入、唤醒词、任务队列与文件撤销

## 适用场景

- 用自然语言让 AI 帮我批量整理文件、发邮件、填网页表单
- 出门后用手机查看和操控家里的电脑
- 把 OpenFall 的工具接进 Claude Code 命令行工作流
- 每早定时打开邮件等重复任务的自动化

## 场景标签

`AI 助手` `GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L3: Tell your computer what to do, by typing or speaking, and it does it. OpenFall opens apps,
> L50: 1. **Claude Code**, if it is installed and signed in
> L53: 3. **Ollama** with a model that can use tools, which runs on your computer

## 星数曲线

```mermaid
xychart-beta
    title "anastoyou/openfall 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-30 6 → 2027-01-02 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c9239f85b767` · [字段定义](../../DATASET.md)*
