# ml-rust/gliderun

⭐ 19 · Rust · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/ml-rust/gliderun) · 组织维护

**三系统桌面 AI 代理：语音/文本下达桌面操作任务**

以 Rust 编写的开源桌面代理，覆盖 macOS、Windows 与 Linux。用户按快捷键呼出命令栏，用语音或文本下达任务；简单命令在本地规则引擎执行，开放式任务由模型读取屏幕与辅助功能树进行多步规划。采用分层架构：Tier 0 规则引擎本地即时执行，Tier 1 本地场景分析与 OCR 定位，Tier 2 流式视觉规划。提供 Preview/Confirm/Live 三种执行控制模式，凭据经系统钥匙串存储，支持转录与规划模型分开配置。提供各平台安装包，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层执行架构：本地规则引擎、本地 OCR/场景分析、模型多步规划
- 支持 Preview/Confirm/Live 三级执行控制，阻塞动作恒被拦截
- 本地 Whisper HTTP 转录或 Gemini 云端转录可分别选配
- 支持 OpenAI/Gemini/Anthropic 兼容自定义端点接入自托管模型

## 适用场景

- 不碰键盘快捷键流程，用语音或一句话让代理操作桌面应用
- 在本地模型/本地转录下离线试用桌面自动化，不共享屏幕与音频
- 在 Preview 模式下先审阅代理计划再放行执行

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L14: Gliderun is an open-source desktop agent for macOS, Windows and Linux. It runs familiar commands like `scroll down`
> L22: |**Tier 0**|Rule engine + `LabelMatchPolicy`|`<1ms`|Instant local commands (`scroll`, `press`, `label`) without a m
> L95: |**Preview** · default|Plans the first turn without sending desktop input.|

## 星数曲线

```mermaid
xychart-beta
    title "ml-rust/gliderun 星数(近 6 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 20
    line [3, 13, 16, 18, 19, 19]
```

2026-12-19 3 → 2026-12-25 19（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `76803f4198df` · [字段定义](../../DATASET.md)*
