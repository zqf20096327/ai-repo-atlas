# the-ternellius/OpenPeeP

⭐ 11 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/the-ternellius/OpenPeeP) · [官网](https://the-ternellius.github.io/OpenPeeP/) · 个人维护

**macOS 语音控制电脑工具：说话即可驱动 Mac 完成操作**

开源的 macOS 语音计算机操控应用：用户口头下达指令，流式 LLM 规划步骤并即时执行，通过自有光标、就地字幕与屏幕标注展示过程。快速路径走辅助功能按键、键码输入与 LaunchServices，VLA 模型（Dexter-1）仅处理手势；内置 tinyasr 本地语音识别、会话与长期记忆、带翻译的听写，危险步骤（发送/删除/支付）需用户确认。大脑可选 Claude、Qwen（Cerebras）或本地 Ollama；提供 DMG 安装包与源码构建两种方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 流式 LLM 规划 + 快速路径优先（辅助功能/键码/菜单毫秒级执行）
- 本地 tinyasr 语音识别，句末约 0.3 秒内开始行动
- Dexter-1 VLA 处理手势，可选组件
- 风险步骤二次确认，禁止输入密码/卡号/验证码

## 适用场景

- 语音创建提醒事项、日历会议等日常 Mac 操作
- 跨任意应用口头指挥点击、输入与标注
- 口述外语邮件并实时翻译成文字

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L8:  Open-source voice computer use for macOS, in the spirit of ChatGPT's Skydive mode.
> L21: Say what you want in your own words. OpenPeeP plans it with a streaming LLM, runs each step the moment it is writte
> L46: - **Fast paths first.** Accessibility presses, real key-code typing, menus and LaunchServices take milliseconds; th

## 星数曲线

```mermaid
xychart-beta
    title "the-ternellius/OpenPeeP 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-19"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-18 11 → 2026-12-19 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `2d1f18cf9104` · [字段定义](../../DATASET.md)*
