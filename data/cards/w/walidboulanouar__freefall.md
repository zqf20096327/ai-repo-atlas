# walidboulanouar/freefall

⭐ 45,261 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/walidboulanouar/freefall) · [官网](freefall.run) · 个人维护

**语音+屏幕操控的 macOS 桌面 AI 代理，说话即可自动点击**

面向 Mac/Windows/Linux 的语音与屏幕代理：流式读取屏幕画面与语音输入，在用户仍在说话时即开始执行，用快速决策模型处理简单判断，由大模型负责规划，每条命令经安全门控后由本机执行器点击操作。支持 OpenAI、Anthropic、Gemini、OpenRouter 或本地模型，提供 Demo 模式（无需 key）与 Dry-run 等四种输入模式。macOS 14+（Apple silicon）为正式支持，Windows/Linux 处于 preview；未签名，需手动放行或用安装脚本校验 SHA256SUMS。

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

- 语音+屏幕流输入，边说边执行，双模型分工（快速决策+规划）
- 支持多种模型后端含本地 Ollama，Demo 模式无需 key 与网络
- 四种输入模式：Dry-run、Background、Drive、Guide，Esc 双击停止
- 发布物带 SHA256SUMS、SBOM 与构建来源证明

## 适用场景

- 用语音让代理替我在任意应用里完成界面点击操作
- 先用 Dry-run 预览代理将在屏幕何处操作再实际执行
- 在无网络的离线环境下用 Demo/本地模型体验代理流程

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L11:  The #1 open-source alternative to OpenAI Skydive. Talk, it clicks.
> L15: Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any 
> L87: The app starts its own brain. Before you pick anything, **See it work first** on the first page runs "scroll down" 

## 星数曲线

```mermaid
xychart-beta
    title "walidboulanouar/freefall 星数(近 14 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 49629
    line [1577, 10540, 24865, 29952, 33274, 35725, 38434, 40056, 41480, 42601, 43557, 44306, 45261, 45261]
```

2026-12-16 1,577 → 2026-12-29 45,261（+43,684）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `29bbc9fb4e41` · [字段定义](../../DATASET.md)*
