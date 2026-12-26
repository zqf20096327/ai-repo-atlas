# 0xAmoxicillin/PromptEN

⭐ 3 · Swift · MIT · 推送 2026-12-22 · [GitHub](https://github.com/0xAmoxicillin/PromptEN) · 个人维护 · 中文 README

**为 AI Coding Agent 用户打造的 macOS/Windows 悬浮中英互译器**

面向使用 Claude Code / Codex / Gemini 等海外 Agent 的开发者，提供灵动岛胶囊形态的悬浮翻译：中文输入秒译成英文并原地替换原文，支持 20+ 语言自动识别互译、语音输入直出译文、历史记录管理。内置面向 Coding Agent 的术语与风格 Prompt 引擎，代码块用占位符保护不被改动。模型后端由用户自行配置（Magpie 网关、OpenAI 兼容中转、Gemini、Claude），请求仅发往用户配置的接口；macOS 版纯 Swift 零第三方依赖，Windows 版提供单文件 exe。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 秒译快捷键删除中文并粘贴英文，终端按字数精确删除、编辑器原地替换
- 20+ 语言自动识别互译，含语音输入（普通话/粤语/英语/日/韩等）
- CodeLiteralShield：≥60 字符代码块以占位符保护后原样回填
- 多后端：Magpie 局域网网关自动发现、OpenAI 兼容中转、Gemini、Claude

## 适用场景

- 跟 Claude Code / Codex 对话时把中文 Prompt 秒译成工程师英文
- 阅读 Agent 英文回复或报错信息时翻回中文
- 用语音说中文直接把译文打进当前输入框

## 场景标签

 · 领域:开发工具/翻译

## 证据(README 行号)

> L7: 跟海外 Agent 对话，不用再把中文复制到豆包来回翻：写一句中文、说一句中文，地道的美式工程师英文就出现在输入框里；**20+ 语言自动互译，不止中英**。
> L85: - **AI Agent 专用 Prompt 引擎**：面向 Claude Code / OpenAI Codex / Google Gemini 的术语校准与风格规则（endpoint、IDOR、authorization by

## 星数曲线

```mermaid
xychart-beta
    title "0xAmoxicillin/PromptEN 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-20 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `37d58896c5de` · [字段定义](../../DATASET.md)*
