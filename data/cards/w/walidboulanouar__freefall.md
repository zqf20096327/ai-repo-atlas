# walidboulanouar/freefall

⭐ 48,248 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/walidboulanouar/freefall) · [官网](freefall.run) · 个人维护

**macOS/Win/Linux 语音+屏幕 agent：说话即操作电脑，接入任意模型**

Freefall 是面向 Mac、Windows、Linux 的语音与屏幕 agent（Win/Linux 为预览版）：流式传输屏幕画面与语音，在用户仍在说话时开始行动，快速决策模型处理即时判断，大模型只负责规划；每条命令经过安全门控再执行，Esc 两次或触碰鼠标键盘即暂停。支持 OpenAI、Anthropic、Gemini、OpenRouter、本地模型或免 key 的 Demo 模式。macOS 需 14+ 且仅支持 Apple silicon；应用未签名，需手动放行或使用带 SHA256 校验的一行安装器。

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

- 语音驱动屏幕操作，边说边执行，Esc 两次随时停止
- 双模型架构：快决策模型处理即时判断，大模型只做规划
- 支持云模型、本地模型与免 key 离线 Demo 模式
- 发布产物带 SHA256SUMS、SBOM 与构建来源证明

## 适用场景

- 在任意应用中用语音下达指令让 agent 代为操作
- 通过菜单栏输入文本让 agent 自动完成任务
- 纯本地模型环境下在 Mac 上运行屏幕 agent

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L15: Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any 
> L87: The app starts its own brain. Before you pick anything, **See it work first** on the first page runs "scroll down" 

## 星数曲线

```mermaid
xychart-beta
    title "walidboulanouar/freefall 星数(近 17 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 52915
    line [1577, 10540, 24865, 29952, 33274, 35725, 38434, 40056, 41480, 42601, 43557, 44306, 45261, 46966, 47679, 48248, 48248]
```

2026-12-16 1,577 → 2027-01-02 48,248（+46,671）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `929a533d252d` · [字段定义](../../DATASET.md)*
