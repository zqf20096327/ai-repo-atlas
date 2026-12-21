# BrackRat/NeatSay

⭐ 20 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/BrackRat/NeatSay) · [官网](https://neatsay.app) · 个人维护 · 中文 README

**面向个人用户的本地 AI 语音输入与本地 Agent 委派工具**

用 Rust、Tauri 2 与 React 构建的 Windows/macOS 原生语音输入工具：按住全局热键即可在光标处实时流式听写并润色，对选中文本口述改写/总结指令；在输入框外圈选屏幕内容并说话，可通过 ACP 协议把任务交给本地 Claude Code、Codex、OpenCode 等 Agent。ASR 与 LLM 可拆分配置 11 家服务商的自有 API key，无中转服务器与订阅锁定，密钥与历史记录本地加密存储。提供 Windows 安装包、macOS dmg 及源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一全局热键按场景自适应：听写/选区改写/本地 Agent 委派
- 经 ACP 协议驱动本地 OpenCode、Claude Code、Codex 等 Agent，敏感命令需授权确认
- ASR 与 LLM 拆分路由 11 家服务商，支持任意 OpenAI 兼容端点
- 个人词典路由到各语音模型的热词通道，历史记录可搜索

## 适用场景

- 在任意应用的输入框里用语音流式听写并自动润色
- 圈选屏幕内容后口述任务，让本地编码 Agent 代为执行文件操作
- 为不同前台应用配置不同的语音润色风格
- 维护个人术语词典以提升专有名词识别准确率

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L30: NeatSay is a native Windows &amp; macOS AI voice-input tool built with Rust, Tauri 2, and React. The name says what
> L42: Circle anything on your screen or point at a folder and speak. NeatSay attaches a screenshot, your pointer trail, a

## 星数曲线

```mermaid
xychart-beta
    title "BrackRat/NeatSay 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21"]
    y-axis "stars" 7 --> 21
    line [8, 16, 17, 20, 20]
```

2026-12-14 8 → 2026-12-21 20（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `a5b44db31f3d` · [字段定义](../../DATASET.md)*
