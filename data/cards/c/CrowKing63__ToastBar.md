# CrowKing63/ToastBar

⭐ 56 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/CrowKing63/ToastBar) · [官网](https://crowking63.github.io/ToastBar/) · 个人维护

**Windows 划词弹出 AI 动作条：翻译/总结/改写/搜索**

Windows 托盘应用：全局监听鼠标与键盘，检测到文本选中后在光标上方弹出浮动动作条，一键执行翻译、总结、改写、Google 搜索或自定义 prompt，结果可替换选中文本、写入剪贴板或弹窗展示。通过任意 OpenAI 兼容端点调用模型，内置十个预设 provider，也支持 Ollama/LM Studio/llama.cpp/vLLM 本地模型离线使用；API key 以 Windows DPAPI 加密。非 AI 的复制、剪切、粘贴、按键模拟等工具动作无需 AI 调用。提供 Microsoft Store、安装包与便携版三种分发方式，源码用 Rust 构建。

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

- 五种触发方式：拖选、双击、键盘选择、长按、自定义热键
- 内置十个 provider 预设，支持任意 OpenAI 兼容端点
- 本地模型离线可用（Ollama/LM Studio/llama.cpp/vLLM），API key 经 DPAPI 加密
- 自定义 prompt 模板（{text} 占位符）与 JSON 动作包导入导出

## 适用场景

- 选中任意文本一键翻译或总结，不打断当前工作
- 用本地模型离线处理划词改写，数据不出本机
- 配置自定义 prompt 作为个人文本处理快捷动作集
- 搭配复制/剪切/搜索等无 AI 工具动作提升划词效率

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L49: - **Utility actions** - Copy, Cut, Paste, key simulation, and Google Search without any AI calls
> L52: - **Bring your own model** - ten built-in presets (OpenRouter including free models, OpenAI, Groq, Google Gemini, D
> L58: - **Privacy** - API keys encrypted with Windows DPAPI; fully offline with local models (Ollama / LM Studio / llama.

## 星数曲线

```mermaid
xychart-beta
    title "CrowKing63/ToastBar 星数(近 6 点)"
    x-axis ["2026-12-05", "2026-12-18", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 51 --> 57
    line [52, 53, 54, 55, 56, 56]
```

2026-12-05 52 → 2027-01-02 56（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `b4e73542068d` · [字段定义](../../DATASET.md)*
