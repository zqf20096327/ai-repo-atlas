# walidboulanouar/freefall

⭐ 46,966 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/walidboulanouar/freefall) · [官网](freefall.run) · 个人维护

**macOS/Win/Linux 语音+屏幕桌面 Agent，兼容任意模型**

开源的语音与屏幕 Agent：将屏幕流与语音流输入规划模型，逐行生成操作命令并经安全门控后在本机执行，快速决策模型处理即时判断以减少大模型负担；Esc 两次停止，触碰鼠标键盘即暂停。支持 OpenAI、Anthropic、Google Gemini、OpenRouter 或本地模型，也可选 Demo 无密钥模式。提供 macOS DMG/一行安装脚本、Windows MSI 与 Linux AppImage（后两者为预览版），安装时可校验 SHA256SUMS 与 SBOM。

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

- 屏幕+语音输入的桌面操作 Agent，边说话边执行
- 支持 OpenAI/Anthropic/Gemini/OpenRouter/本地模型（Ollama）与无密钥 Demo 模式
- 双层模型机制：大模型规划、快速决策模型回答即时判断
- 发布文件附带 SHA256SUMS、SBOM 与签名构建证明

## 适用场景

- 语音指挥电脑完成打开应用、点击界面等操作
- 接入本地 Ollama 模型在离线环境试用桌面 Agent
- 用 CLI 的 dry run 模式无密钥体验屏幕规划流程

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L11:  The #1 open-source alternative to OpenAI Skydive. Talk, it clicks.
> L15: Freefall is a voice and screen agent for Mac, Windows and Linux (Windows and Linux in preview) that works with any 

## 星数曲线

```mermaid
xychart-beta
    title "walidboulanouar/freefall 星数(近 14 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 0 --> 51504
    line [1577, 10540, 24865, 29952, 33274, 35725, 38434, 40056, 41480, 42601, 43557, 44306, 45261, 46966]
```

2026-12-16 1,577 → 2026-12-30 46,966（+45,389）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `fb0d30b4d4e2` · [字段定义](../../DATASET.md)*
