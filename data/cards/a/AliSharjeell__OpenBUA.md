# AliSharjeell/OpenBUA

⭐ 69 · TypeScript · 推送 2026-12-12 · [GitHub](https://github.com/AliSharjeell/OpenBUA) · [官网](www.openbua.com) · 个人维护

**在用户已登录浏览器本地运行的自主 AI 浏览器代理 Chrome 扩展**

OpenBUA 是以 Chrome 扩展（Manifest V3）形式构建的自主浏览器代理，直接运行在用户日常浏览器会话中，复用已有的 cookies 与登录态。它提供实时 DOM 感知、多步导航、表单填写、多标签编排、逐步流式的调研预览，以及全局/标签两级自学习记忆系统。模型接入采用 BYOK：可直接配置 OpenAI 兼容 API，或通过厂商 CLI（Codex/Claude Code/OpenCode/Cursor/Grok）复用订阅；遇到验证码时以人工介入方式处理。从源码构建后以 Load unpacked 方式加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 复用用户已登录会话，数据留在本地，提示词直达 AI 提供商
- 调研过程增量流式写入 Preview 标签页，含 Markdown 表格修复引擎
- 全局/标签两级记忆系统与文档上传解析（pdfjs-dist）
- HITL 验证码处理与多窗口并行子代理

## 适用场景

- 在 LinkedIn 等平台跨页搜索并汇总结构化调研表格
- 自动填写求职申请与注册向导表单
- 用已登录 Gmail/Outlook 发送外联邮件
- 一键将媒体与文案发布到多个社交平台

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: **OpenBUA** (Open Browser Use Agent) is an open-source, autonomous AI browser agent built as a Chrome Extension (Man
> L56: Because OpenBUA runs directly in your existing browser, it executes end-to-end autonomous workflows without login b

## 星数曲线

```mermaid
xychart-beta
    title "AliSharjeell/OpenBUA 星数(近 11 点)"
    x-axis ["2026-11-18", "2026-11-21", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-16", "2026-12-17"]
    y-axis "stars" 58 --> 70
    line [59, 60, 61, 62, 63, 64, 65, 66, 67, 69, 69]
```

2026-11-18 59 → 2026-12-17 69（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `84842ed78457` · [字段定义](../../DATASET.md)*
