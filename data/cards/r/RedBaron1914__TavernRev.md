# RedBaron1914/TavernRev

⭐ 13 · TypeScript · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/RedBaron1914/TavernRev) · 个人维护

**Android/Windows 原生角色扮演 AI 聊天客户端**

基于 Rust 与 Tauri 构建的角色扮演聊天客户端，为 Android 与 Windows 提供原生安装包，界面离线可用、对话由在线 AI 后端完成。功能包括多角色群聊与发言路由、Dropbox/Google Drive 增量云同步、分支剧情与 swipe 重掷、Markdown/KaTeX/HTML 富文本、STScript 异步脚本与 JavaScript 扩展系统。兼容 SillyTavern 聊天记录导出导入与 V2 角色卡；本地 RAG 长期记忆由 SQLite + ONNX 嵌入在 CPU 上完成，无需外部 Python 服务。当前为 Beta（v1.6.7），提示更新前备份聊天记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 原生 Android（.apk）与 Windows（.msi）安装包，离线界面 + 在线 AI 后端
- 本地 RAG 长期记忆：SQLite + ONNX 嵌入，全部在 CPU 本地计算
- 多角色群聊：mention/轮询/手动发言路由与群场景上下文
- SillyTavern .jsonl 聊天记录与 V2 角色卡（PNG/JSON）导入导出

## 适用场景

- 在手机上进行多角色 AI 角色扮演对话
- 在 PC 与移动端之间通过云同步迁移角色与聊天记录
- 接入自有 OpenAI 兼容 API 或 KoboldCPP 等本地后端

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: A next-generation, high-performance character chat client designed for speed and compatibility.
> L43: - **Google Gemini 2.5 & 3.0**: Native support for the latest models with **Thinking Level** control (Low/High/Budge

## 星数曲线

```mermaid
xychart-beta
    title "RedBaron1914/TavernRev 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-31"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-01 12 → 2026-12-31 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ce452f26d994` · [字段定义](../../DATASET.md)*
