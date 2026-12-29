# minitap-ai/mobile-use

⭐ 3,502 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/minitap-ai/mobile-use) · [官网](https://minitap.ai) · 组织维护

**用自然语言驱动 AI agent 操作 Android/iOS 设备**

mobile-use 是一个开源 AI agent，通过自然语言指令控制 Android 或 iOS 设备执行任务，如发送消息、在应用间导航、按描述抓取并结构化应用内数据（如输出 JSON）。基于 LangChain/LangGraph 构建多 agent 系统，LLM 提供方可配置，也支持任何 OpenAI 兼容接口或本地模型。提供 Docker 快速启动（仅 Android）与源码手动安装两种方式；iOS 仅支持模拟器，物理 iOS 设备尚未支持，对游戏类应用因缺少无障碍树数据效果有限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言控制真实 Android/iOS 设备界面
- 自然语言描述即可从任意应用抓取数据并输出结构化格式（如 JSON）
- 支持 OpenAI、Google、xAI、OpenRouter、MiniMax、Anthropic 等 LLM 提供方，及本地/OpenAI 兼容后端
- README 称在 AndroidWorld benchmark 达成 100% 完成率，并附研究论文引用

## 适用场景

- 用一句话让手机自动完成消息发送、应用导航等任务
- 从 App 中提取信息并按自定义 JSON 格式输出
- 对 Android/iOS 应用进行自然语言驱动的自动化测试（QA）
- 接入自选 LLM 提供方或本地模型运行移动自动化 agent

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: Mobile-use is a powerful, open-source AI agent that controls your Android or IOS device using natural language. It 
> L26: - 📊 **Data Scraping**: Extract information from any app and structure it into your desired format (e.g., JSON) usin
> L252: ## 🔎 Agentic System Overview

## 星数曲线

```mermaid
xychart-beta
    title "minitap-ai/mobile-use 星数(近 25 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 3420 --> 3509
    line [3427, 3431, 3434, 3437, 3438, 3442, 3445, 3448, 3458, 3460, 3461, 3468, 3469, 3470, 3471, 3477, 3478, 3481, 3485, 3487, 3491, 3497, 3500, 3502, 3502]
```

2026-11-30 3,427 → 2026-12-29 3,502（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `0ca0d7f64e46` · [字段定义](../../DATASET.md)*
