# CrowKing63/ToastBar

⭐ 52 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/CrowKing63/ToastBar) · [官网](https://crowking63.github.io/ToastBar/) · 个人维护

**Windows 划词弹出 AI 操作栏：翻译/总结/改写/自定义提示词**

ToastBar 是一个 Windows 托盘应用：全局监听鼠标与键盘，划选文本后在光标上方弹出浮动操作栏，一键执行翻译、总结、改写、Google 搜索或自定义提示词动作。接入任何 OpenAI 兼容 API（OpenAI/OpenRouter/Ollama/LM Studio），API 密钥用 Windows DPAPI 加密；LLM 动作在保存密钥前隐藏，复制/剪切/粘贴/按键模拟等实用动作不调用 AI。提供安装包与便携版，单 Rust 二进制无 .NET 依赖，支持 10 种语言界面与 JSON 动作包导入导出。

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

- 5 种划词触发方式：鼠标拖选、双击、Shift+方向键、长按、自定义热键
- 接入任何 OpenAI 兼容端点，本地模型走 Ollama/LM Studio 免 API key
- 自定义提示词模板（{text} 占位符）与动作包 JSON 导入导出
- API 密钥经 Windows DPAPI 加密，本地模型下完全离线

## 适用场景

- 划词即翻译/总结/改写，不想为 Snipdo 付订阅费
- 用本地 Ollama 模型离线处理选中文本
- 为常用操作配置自定义快捷提示词与按键模拟

## 场景标签

`AI 助手` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: ToastBar is a lightweight Windows tray app that pops up an AI-powered action bar whenever you select text, letting y
> L21: The triggers can be toggled one by one in Settings. Actions are filtered at runtime: LLM actions stay hidden until 
> L43: - **Bring your own model** - works with OpenAI, OpenRouter (including free models), Ollama, LM Studio, or any OpenA

## 星数曲线

```mermaid
xychart-beta
    title "CrowKing63/ToastBar 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-12-05 52 → 2026-12-06 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `a7c5c7762c54` · [字段定义](../../DATASET.md)*
