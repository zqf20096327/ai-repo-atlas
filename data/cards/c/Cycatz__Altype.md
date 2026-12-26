# Cycatz/Altype

⭐ 7 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/Cycatz/Altype) · [官网](https://altype.org) · 个人维护

**Linux 输入法内嵌的行内文本助手，按键调用 LLM 改写翻译**

Altype 是一个以 fcitx5 模块形式运行的行内文本助手：在任意应用中按 Alt+/ 即可把光标处文本发送给所选工具（内置 LLM 客户端 altype-llm、CLI agent、Emacs、字典或 shell 脚本），结果以候选窗口形式出现在光标处，选中后原地替换文本。面向 Linux 用户，保留原有输入法（Rime/Mozc/Hangul）不受影响。隐私机制包括仅在触发键按下时读取文本、密码字段自动禁用、API 密钥掩码、never_send 规则与默认关闭的历史记录。限制：尚不支持 macOS/Windows，IBus 支持为实验性，README 自述仍处早期、配置接口可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 fcitx5 模块在任意应用光标处弹出候选窗口并原地替换文本
- 内置 altype-llm 客户端，支持 OpenAI/Anthropic/Gemini 及 OpenAI 兼容服务
- 可配置 shell 管道、CLI agent、离线 StarDict 词典等插件，并按应用设置上下文规则
- 隐私控制：密码字段禁用、密钥掩码（gitleaks 规则）、never_send 规则、历史默认关闭

## 适用场景

- 在任意应用中按键让 AI 改写、润色或翻译刚输入的文本
- 保留 Rime/Mozc 等输入法的同时获得行内 AI 辅助
- 为不同应用配置不同插件行为（如邮件用正式语气、密码管理器禁用发送）
- 接入自己的脚本或词典实现行内查询与替换

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L13: *Platform:* Linux, with fcitx5 (IBus support is experimental). Altype does not
> L124: For example, I press =Alt+/=, pick *Rewrite* to ask an AI to check my text and
> L128: *Ready to use, and you can change all of it.* It comes with =Alt+/= (plugin

## 星数曲线

```mermaid
xychart-beta
    title "Cycatz/Altype 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-17", "2026-12-24", "2026-12-26"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-13 5 → 2026-12-26 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `063ba521a810` · [字段定义](../../DATASET.md)*
