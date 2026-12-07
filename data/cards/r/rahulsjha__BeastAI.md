# rahulsjha/BeastAI

⭐ 4 · TypeScript · GPL-3.0 · 推送 2026-11-10 · [GitHub](https://github.com/rahulsjha/BeastAI) · 个人维护

**macOS 面试 AI 副驾：读屏/听会并即时作答**

基于 Tauri 2（React + Rust）的 macOS 悬浮条应用，面向面试场景：读取屏幕上的题目（LeetCode、HackerRank、文档、报错）或听取会议中说话者与面试者的语音，按 Concept/Design/Code/Debug 四种模式生成结构化回答。Concept/Design 走 Groq `gpt-oss-120b`（约 1–3 秒），Code/Debug 通过用户已有的 Claude Code 登录调用 Claude Opus。支持区域截图、多截图追问、历史记录、文件附件（简历/PDF/日志）与 Solve screen 轮询答题。GPL-3.0 许可，密钥存于本地 `.env.local`。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取屏幕题目或会议语音，按四种模式生成固定结构的回答
- Concept/Design 用 Groq 秒级回答，Code/Debug 经 Claude Code 登录用 Claude Opus
- 悬浮条不显示在屏幕共享中，且从自身截图中隐藏
- 全屏/区域截图、多图追问、历史续聊与文档附件

## 适用场景

- 编码面试中截图题目并获取解题思路与代码
- 系统设计轮获取需求、估算、API 与架构图式回答
- 会议中自动听取面试者与面试官提问并作答
- 附加简历或日志回答行为面与调试问题

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L7:  An always-on-top AI assistant that reads the question on your screen or hears it in the meeting — and answers in se
> L9:  Free and open source — an alternative to paid interview copilots. Bring your own free Groq key; Code and Debug run 
> L110: |**Concept · Full**|Definition · use case · diagram · example|Groq `gpt-oss-120b`|1–3 s|

## 星数曲线

```mermaid
xychart-beta
    title "rahulsjha/BeastAI 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2026-12-07 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8391f6780423` · [字段定义](../../DATASET.md)*
