# minitap-ai/mobile-use

⭐ 3,504 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/minitap-ai/mobile-use) · [官网](https://minitap.ai) · 组织维护

**用自然语言操控真实 Android/iOS 设备完成任务的 AI agent**

开源 AI agent，通过自然语言指令控制 Android 或 iOS 设备，理解命令后与 UI 交互执行任务，如发送消息、导航应用，并可按自然语言描述从应用中抓取数据并输出结构化 JSON。基于多 agent 架构（含 LangGraph 相关主题标签），LLM 提供方可配置，支持 OpenAI 兼容接口与本地模型。README 注明对游戏类应用效果有限（无无障碍树数据）；物理 iOS 设备暂不支持，仅支持 iOS 模拟器；Docker 快速启动目前仅覆盖 Android。以 PyPI 发布并提供文档与论文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自然语言控制 Android/iOS 设备执行任务
- 按自然语言描述抓取应用数据并输出结构化 JSON（如 JSON）
- LLM 提供方可配置，支持 openai-api 兼容接口与本地 LLM
- README 称完成 AndroidWorld 基准全部任务

## 适用场景

- 用自然语言让手机自动完成发消息、导航应用等操作
- 从任意 App 中提取信息并整理成结构化数据
- 移动应用的自动化 QA 测试

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18: Mobile-use is a powerful, open-source AI agent that controls your Android or IOS device using natural language. It 
> L26: - 📊 **Data Scraping**: Extract information from any app and structure it into your desired format (e.g., JSON) usin
> L27: - 🔧 **Extensible & Customizable**: Easily configure different LLMs to power the agents that power mobile-use. Suppo

## 星数曲线

```mermaid
xychart-beta
    title "minitap-ai/mobile-use 星数(近 24 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3427 --> 3511
    line [3434, 3437, 3438, 3442, 3445, 3448, 3458, 3460, 3461, 3468, 3469, 3470, 3471, 3477, 3478, 3481, 3485, 3487, 3491, 3497, 3500, 3502, 3503, 3504]
```

2026-12-03 3,434 → 2027-01-01 3,504（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `69dc68824077` · [字段定义](../../DATASET.md)*
