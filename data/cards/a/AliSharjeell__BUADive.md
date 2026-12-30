# AliSharjeell/BUADive

⭐ 967 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/AliSharjeell/BUADive) · 个人维护

**Rust 编写的 Windows 桌面操作 Agent，可语音中途插话改指令**

面向 Windows x64 的计算机使用 Agent：用户以语音或文字下达桌面任务，本地点命令路由处理明确指令，模型决策部分通过已有的 CLI 订阅（Codex、Claude Code、Antigravity、Cursor、OpenCode 等）或 OpenAI/Anthropic/Gemini API key 接入。机制上用 Windows UI Automation 提供控件列表、本地 CV 循环做变化检测、每 10 轮后台预压缩上下文；语音识别本地运行（Moonshine/Silero VAD）。限制：仅支持 Windows，模型调用消耗用户已有订阅配额，安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音边说边改：约每三词发送部分转写，可中断、暂停、恢复嵌套任务
- 本地命令路由与语义等待，减少模型调用轮次
- 每 10 轮自动滚动到新会话并后台预压缩上下文
- 本地语音识别（Moonshine Medium Streaming + Silero VAD），支持俄语 GigaAM v4

## 适用场景

- 语音口述让 Agent 打开应用、点按钮、填表单
- 画图或操作 3D 视口等空间任务的中途修正
- 长任务中插入临时指令后再回到原任务

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A Ultra Fast Computer Use Agent For Windows, built in RUST.**
> L23: Already signed in to a supported CLI? Choose it under **Settings → Providers** and use the model access you already
> L43: BUA Dive saves time by deciding which work Windows can do locally and which decisions need a model. Before the firs

## 星数曲线

```mermaid
xychart-beta
    title "AliSharjeell/BUADive 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 179 --> 1038
    line [250, 967]
```

2026-12-28 250 → 2026-12-30 967（+717）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `86dc23e09e8b` · [字段定义](../../DATASET.md)*
