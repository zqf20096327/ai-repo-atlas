# Souravdey777/notchling

⭐ 159 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Souravdey777/notchling) · [官网](https://notchling.souravdey.space) · 个人维护

**Mac 刘海里的开源桌面伴侣：监控 Claude Code 并代为操作电脑**

常驻 Mac 刘海区的 Electron 应用，通过异步 hook 接收 Claude Code 会话事件并在刘海岛展示状态（阅读/编辑/运行/完成/待确认），同时提供两种主动能力：受控的电脑操作（带 Allow/Cancel 确认的鼠标键盘操作）与按住 Fn 的全局听写（本地转写后经 Claude 模型清理格式再输入光标处）。架构为本地 server（127.0.0.1:4848）+ SSE + three.js 页面，事件不落盘。需自带 Anthropic API key；语音转写本地完成，可选 whisper-cli。仅支持 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 监视 Claude Code 会话事件并按优先级展示 8 种状态
- 带 Allow/Cancel 确认的电脑操作（computer use）
- 按住 Fn 全局听写：本地转写 + Claude 清理后输入光标处
- 本地语音：Apple 语音识别 / 可选 whisper-cli，语音回复用 Kokoro-82M

## 适用场景

- 不盯屏幕时掌握多个 Claude Code 会话进度与待确认请求
- 语音指挥应用代为操作 Mac 上的任务
- 在任何应用的输入处按 Fn 口述邮件/消息/提示词

## 场景标签

`GUI 自动化` `语音识别` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A small furry creature who lives in your Mac's notch.
> L9:  An open-source alternative to OpenAI's Skydive that lives in your notch and runs on the model you choose, including
> L12:  macOS only (Apple Silicon recommended) · bring your own Anthropic API key · MIT

## 星数曲线

```mermaid
xychart-beta
    title "Souravdey777/notchling 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 0 --> 174
    line [3, 46, 96, 159]
```

2026-12-18 3 → 2026-12-21 159（+156）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `10a1c5ed4346` · [字段定义](../../DATASET.md)*
