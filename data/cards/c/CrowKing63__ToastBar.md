# CrowKing63/ToastBar

⭐ 52 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/CrowKing63/ToastBar) · [官网](https://crowking63.github.io/ToastBar/) · 个人维护

**Windows 划词弹出 AI 动作栏：翻译/摘要/改写/自定义提示词**

一个轻量级 Windows 托盘应用，全局监听鼠标与键盘，在用户选中文本时于光标上方弹出浮动动作条，一键执行翻译、摘要、改写、搜索或自定义提示词模板（用 {text} 占位符）。支持五种触发方式与触发灵敏度调节。LLM 接入任意 OpenAI 兼容端点（OpenAI、OpenRouter、Ollama、LM Studio），API key 经 Windows DPAPI 加密；非 AI 的剪贴板/按键模拟动作无需任何 AI 调用。提供安装包与便携版，也可用 Rust 工具链从源码构建，发布目前未做代码签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 划词即弹出动作条，五种触发方式（拖选/双击/键盘/热键/长按）
- 接入任意 OpenAI 兼容 API，支持 Ollama/LM Studio 本地模型完全离线
- 自定义提示词模板与动作包 JSON 导入导出
- 单 Rust 二进制（egui/Win32），无 .NET 运行时依赖

## 适用场景

- 在任意 Windows 应用中划词翻译或摘要
- 用本地模型离线完成文本改写，无需 API key
- 配置自定义提示词一键执行日常文本处理
- 无 AI 场景下用作剪贴板/搜索快捷工具栏

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: ToastBar is a lightweight Windows tray app that pops up an AI-powered action bar whenever you select text, letting y
> L46: - **Utility actions** - Copy, Cut, Paste, key simulation, and Google Search without any AI calls
> L54: - **Privacy** - API keys encrypted with Windows DPAPI; fully offline with local models (Ollama / LM Studio)

## 星数曲线

```mermaid
xychart-beta
    title "CrowKing63/ToastBar 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-09"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-12-05 52 → 2026-12-09 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `9a0abf050698` · [字段定义](../../DATASET.md)*
