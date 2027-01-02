# AliSharjeell/BUADive

⭐ 1,652 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/AliSharjeell/BUADive) · 个人维护

**Rust 编写的桌面电脑操作 Agent：语音边说边改任务**

运行于 Windows/macOS/Linux 的电脑使用 Agent，用 Rust 编写。它读取屏幕控件的紧凑列表，单次模型回复内执行多个动作，并在本地观察屏幕变化；简单命令由本地路由直接执行，不经模型。语音识别在本地运行，支持任务中途改口与打断。模型接入方式包括已有订阅账号（Codex/Claude Code 等）、API key、OpenAI 兼容端点及本地模型；密钥存入系统密钥链，发送、购买、删除前会请求确认。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地命令路由：清晰指令在 PC 上直接执行，不调用模型
- 本地语音识别支持多语言，语音识别不出本机
- 每约三个词把部分转写送入运行中的任务，支持中途改向
- 发送/购买/删除前确认，避开密码管理器，密钥存系统密钥链

## 适用场景

- 说一句话让 Agent 打开应用并完成桌面任务
- 任务运行中说新指令改变方向或追加排队任务
- 用已有的 ChatGPT/Claude 订阅驱动电脑操作，不另付费用
- 需要本地语音识别与可见操作时间线的桌面自动化

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11:  An ultra-fast computer-use agent for Windows, macOS and Linux, built in Rust.
> L25: - **Use the AI you already pay for.** Sign in with ChatGPT (Codex), Claude Code, Antigravity, Cursor, OpenCode, Gro
> L26: - **Fast where it counts.** Simple commands run on your PC without asking a model. For everything else it reads the

## 星数曲线

```mermaid
xychart-beta
    title "AliSharjeell/BUADive 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 132 --> 1553
    line [250, 967, 1277, 1435, 1435]
```

2026-12-28 250 → 2027-01-02 1,435（+1,185）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `50777229043d` · [字段定义](../../DATASET.md)*
