# BrackRat/NeatSay

⭐ 34 · Rust · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/BrackRat/NeatSay) · [官网](https://neatsay.app) · 个人维护 · 中文 README

**给 Windows/macOS 用户的语音输入与本地 Agent 任务分发工具**

基于 Rust + Tauri 2 + React 的原生语音输入工具：按全局热键后根据上下文自适应——文本框内流式听写并润色、选中文字口述改写、输入框外附带屏幕截图与指针轨迹把任务经 ACP 协议路由给本地 coding Agent（Claude Code、Codex、OpenCode 等）。ASR 与 LLM 可在 11 家服务商间自由拆分搭配，使用用户自己的 API key 直连、无中转服务器；敏感 Agent 命令需明确授权。提供 Windows 安装包与 macOS .dmg，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一全局热键按场景自适应：听写/选区改写/Agent 任务三种模式
- 经 ACP 协议把圈选内容与口述任务路由给本地 Agent，敏感命令需 Deny/Allow 授权
- ASR 与 LLM 可跨 11 家服务商拆分组合，支持 OpenAI 兼容端点
- 本地加密存储 API key 与历史记录，零遥测、无中转服务器

## 适用场景

- 在任意输入框长按热键口述并实时润色成文
- 选中一段文字后口述指令让它原地改写或总结
- 圈选屏幕内容把文件批处理任务交给本地 coding Agent
- 为中文术语维护个人词典提升识别准确度

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L30: NeatSay is a native Windows &amp; macOS AI voice-input tool built with Rust, Tauri 2, and React. The name says what
> L34: - **In a text field**: real-time streaming dictation and style polishing directly at your cursor.
> L56: Choose from built-in (*Light*, *Natural*, *Concise*) or custom prompt styles, map them automatically per foreground

## 星数曲线

```mermaid
xychart-beta
    title "BrackRat/NeatSay 星数(近 12 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 36
    line [8, 16, 17, 20, 21, 22, 24, 25, 28, 33, 34, 34]
```

2026-12-14 8 → 2027-01-02 34（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `5eacf6bd776f` · [字段定义](../../DATASET.md)*
