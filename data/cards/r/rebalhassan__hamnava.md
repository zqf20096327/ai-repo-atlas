# rebalhassan/hamnava

⭐ 9 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/rebalhassan/hamnava) · 个人维护

**看屏幕、语音回答、画图讲解并代操作桌面的 AI 桌宠**

一款桌面宠物应用：按住快捷键提问，读取屏幕内容并在应用界面圈画出答案位置，可在 2D/3D 画布上逐步绘制讲解，还能控制鼠标键盘代为执行任务（敏感步骤先确认）。模型可自选：本地经 Ollama 或自带 API key 的云端供应商；语音输出经 ElevenLabs。语音在本机转写，记忆存于本机加密数据库，支持接入本地 MCP 服务器。Windows 为主要平台，macOS 提供下载，Linux 仅可源码运行（Wayland 实验性）。作者自述为早期软件（0.2）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 屏幕问答并直接在目标应用上圈画标注
- 2D/3D 画布逐步绘制讲解（如可旋转的 3D 模型）
- Agent 代操作：点击、输入、开关应用、读写允许目录内的文件、联网搜索，最多四个后台子代理
- 语音在本机转写；记忆存于本机加密数据库；动作由固定策略规则校验，无 shell 工具

## 适用场景

- 对着屏幕问软件操作问题并看它在对应按钮上圈画
- 让 AI 代为点击、输入、开应用完成桌面任务
- 要求讲解时在画布上生成 2D 图解或 3D 模型
- 任意输入框的本地语音听写（Windows）

## 场景标签

`语音识别` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  A small desktop pet that sees your screen, answers out loud, draws on what you're looking at, and can do the task f
> L16: Hold a key, ask "where do I change the export format?", and let go. Hamnava looks at your screen and circles the bu
> L27: - **Does tasks.** Clicks, types, opens apps, reads and writes files in folders you allow, and searches the web. It 

## 星数曲线

```mermaid
xychart-beta
    title "rebalhassan/hamnava 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 7 --> 9
    line [8, 8]
```

2027-01-01 8 → 2027-01-02 8（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `afdb6256707d` · [字段定义](../../DATASET.md)*
