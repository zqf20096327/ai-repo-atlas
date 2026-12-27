# walidboulanouar/freefall

⭐ 44,306 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/walidboulanouar/freefall) · [官网](freefall.run) · 个人维护

**macOS 语音+屏幕 agent：说话即自动操作屏幕**

Freefall 是面向 Mac（Windows/Linux 预览）的语音与屏幕 agent，适配 OpenAI、Anthropic、Google Gemini、OpenRouter 及本机模型。它流式传输屏幕画面与语音，边听边行动，由快速决策模型处理简单判断、大模型负责规划；每条命令经安全门后由本机执行器执行，双击 Esc 可随时中止，触碰鼠标键盘会暂停。提供菜单栏应用、四种输入模式（Dry-run/Background/Drive/Guide）、SHA-256 校验安装器与 Demo/Local 免 key 选项，密钥存于登录 Keychain。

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

- 语音+屏幕流输入，说话中即开始执行操作
- 分层架构：大模型规划 + 快速决策模型回答简单判断
- Dry-run/Guide 等四种模式与双击 Esc 中止的安全机制
- Demo/Local（Ollama）模式无需 API key 即可运行

## 适用场景

- 在任意应用中说一句话让光标点击完成操作
- 无网络环境下用本机 Ollama 模型驱动屏幕 agent
- macOS 上让 agent 引导说明操作（Guide 模式）
- 通过 dry run 预演 agent 将要执行的点击位置

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any 
> L87: The app starts its own brain. Before you pick anything, **See it work first** on the first page runs "scroll down" 

## 星数曲线

```mermaid
xychart-beta
    title "walidboulanouar/freefall 星数(近 12 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 48578
    line [1577, 10540, 24865, 29952, 33274, 35725, 38434, 40056, 41480, 42601, 43557, 44306]
```

2026-12-16 1,577 → 2026-12-27 44,306（+42,729）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `911ea684846e` · [字段定义](../../DATASET.md)*
