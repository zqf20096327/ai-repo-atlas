# DefensiveSniper/Waisland

⭐ 27 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/DefensiveSniper/Waisland) · 个人维护 · 中文 README

**驻留 MacBook 刘海的个人 AI 代理，支持后台操控应用与浏览器**

macOS 刘海形态的个人 AI 代理（alpha 阶段，应用 UI 为中文）：通过辅助功能树在后台驱动任意应用（支持唤醒 Electron/Chromium/Flutter 的隐藏 AX 树），内置自建 CEF Chromium 浏览器经进程内 CDP 操控；提供长期记忆、记忆图谱、Markdown 项目 wiki、定时任务、Spaces 页面与技能蒸馏。模型接入采用 OpenAI/Anthropic 三种协议，支持自建端点或兼容网关；支持 iPhone/Apple Watch 配对与端到端加密中继。需授予辅助功能与屏幕录制权限，自签名证书需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 辅助功能树驱动的后台计算机操作，不移动光标
- 自建 CEF Chromium 浏览器经进程内 CDP 由 agent 驱动
- AX 树不可用时以 YOLO 与 macOS Vision OCR 定位控件
- 长期记忆按嵌入检索，wiki 接收外部 agent（Claude Code/Codex）经 MCP 提交并合并

## 适用场景

- 自然语言安排日程并避开已有安排
- 定时聚合新闻源生成摘要页面
- 回溯昨日浏览过的内容并设提醒
- 后台代填表单、代发邮件并在手机/手表上审批

## 场景标签

`浏览器自动化` `GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L3: **A personal AI agent that lives in your Mac’s notch.**
> L113: Waisland keeps personal memory, a project wiki and conversation history on your Mac. It can send clicks and keystr
> L145: |**Providers**|OpenAI Chat Completions, OpenAI Responses, and Anthropic Messages wire protocols — point `base_url`

## 星数曲线

```mermaid
xychart-beta
    title "DefensiveSniper/Waisland 星数(近 9 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 9 --> 28
    line [10, 17, 18, 19, 24, 25, 26, 27, 27]
```

2026-12-14 10 → 2027-01-01 27（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a7f2ec96add2` · [字段定义](../../DATASET.md)*
