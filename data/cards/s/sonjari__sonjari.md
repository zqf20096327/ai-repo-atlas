# sonjari/sonjari

⭐ 14 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/sonjari/sonjari) · [官网](https://sonjari.com) · 组织维护

**让 Claude 等 AI 把任务交到本机执行，本地 AI 代理**

面向 Windows 与 Mac 的本地执行型子代理：通过 MCP 接收 Claude Code、Codex、Cursor 等主 AI 交来的整段任务，在本机的 Chrome、文件与显卡上完成并只回传结果、来源与操作回执，以节省主 AI 的上下文与用量额度。首次启动自动测量硬件并挑选合适的本地模型；浏览器操作在用户登录的 Chrome 内进行，遇登录、CAPTCHA、支付会交还人工。附加 3D/视频/歌曲等 Packs，部分采用 PolyForm 非商业许可，应用本体为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经 MCP 接收 Claude Code/Codex/Cursor 等 7 种主 AI 的整段任务，仅回传结果与来源
- 在本机登录的 Chrome 中执行页面操作，遇登录/CAPTCHA/支付交还人工
- 首次启动向导自动测量硬件并挑选模型与上下文大小
- Packs 提供绘图转 3D 模型与打印文件、视频草剪、歌曲候选等本机生成

## 适用场景

- 让 Claude Code 把读网页/翻页的慢任务交到家里电脑执行，省下订阅用量
- 在本机浏览器中自动完成需要登录态的网页操作
- 由一句话生成 3D 模型与 3D 打印文件
- 在家通过 Discord 机器人给电脑派任务，审批留在本机

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L36:  Takes work from the AI you already use Claude Code, Claude Desktop, Codex, Cursor, Hermes, Gemini CLI and Antigrav
> L83: The app installs in a few minutes. On first launch it picks a model that fits your machine and downloads it — sever
> L125: The 3D, video and song packs are under PolyForm Noncommercial or PolyForm Small Business 1.0.0,

## 星数曲线

```mermaid
xychart-beta
    title "sonjari/sonjari 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-26", "2027-01-02"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-03 12 → 2027-01-02 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `f5be3a5fe5ab` · [字段定义](../../DATASET.md)*
