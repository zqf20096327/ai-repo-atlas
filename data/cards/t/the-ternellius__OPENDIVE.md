# the-ternellius/OPENDIVE

⭐ 10 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/the-ternellius/OPENDIVE) · [官网](https://the-ternellius.github.io/OPENDIVE/) · 个人维护

**macOS 语音操控电脑的开源工具：说话即让 AI 代操作**

面向 macOS（14+，Apple Silicon）的开源语音计算机使用工具：用户口头下达指令，流式 LLM 规划步骤并逐步执行，辅以代理光标、字幕与屏幕标注展示过程。执行层优先走毫秒级快路径（辅助功能点击、真实键码输入、菜单与 LaunchServices），手势类动作交由可选的 Dexter-1 VLA 模型处理。大脑可切换 Claude、Qwen（Cerebras）或本地 Ollama；语音识别由端侧 tinyasr 完成。提供 setup.sh 源码构建方式，需授权辅助功能、屏幕录制等系统权限；危险操作前设有确认机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 端侧 tinyasr 语音识别，边说边规划，句子结束后约 0.3 秒开始执行
- 快路径优先：辅助功能点击/键码/菜单毫秒级执行，VLA 仅处理手势
- Claude/Qwen/Ollama 三种大脑可随时切换，API 密钥存于 macOS Keychain
- 危险步骤前停顿确认：发送前 5 秒倒计时，删除与支付需回车确认

## 适用场景

- 用语音让 AI 代我操作 Mac 上的应用和网页
- 说俄语口述邮件并让 AI 翻译成英文输入
- 一边处理一个任务一边让它后台等待并接续执行

## 场景标签

`GUI 自动化` `语音识别` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L5:  Talk to your Mac. Pip does the clicking.
> L19: Say what you want in your own words. OPENDIVE plans it with a streaming LLM, runs each step the moment it is writte
> L63: |**Claude** (Anthropic)|the default; understands tasks best; Fastest adds fast mode|

## 星数曲线

```mermaid
xychart-beta
    title "the-ternellius/OPENDIVE 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-17"]
    y-axis "stars" 7 --> 11
    line [8, 10]
```

2026-12-16 8 → 2026-12-17 10（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7f9a8320029d` · [字段定义](../../DATASET.md)*
