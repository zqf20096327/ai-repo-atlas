# CrowKing63/ToastBar

⭐ 52 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/CrowKing63/ToastBar) · [官网](https://crowking63.github.io/ToastBar/) · 个人维护

**Windows 划词弹出 AI 动作栏：翻译/总结/改写/自定义提示**

ToastBar 是 Windows 托盘应用，全局监听鼠标与键盘，在选中文本时光标上方弹出动作条，一键执行翻译、总结、改写、Google 搜索或自定义提示。支持五种触发方式（拖选、双击、键盘选择、快捷键、长按），动作按上下文过滤：LLM 动作需先保存 API key，写动作仅出现在可编辑控件。模型侧采用任意 OpenAI 兼容 API，支持本地模型离线使用；API key 经 Windows DPAPI 加密。Rust 单二进制实现，MIT 许可，发布版未签名可能触发杀软误报。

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

- 五种选词触发方式（拖选/双击/Shift 键选/自定义快捷键/长按）
- 任意 OpenAI 兼容端点，含 Ollama/LM Studio 本地离线运行
- 自定义提示模板用 {text} 占位，动作集可 JSON 导入导出
- 10 语言本地化界面与 Dark/Light/System 主题

## 适用场景

- 在任意应用中划词后一键翻译或总结
- 自定义提示词做统一的文本改写流程
- 无网或本地模型环境下离线处理选中文本
- 用免费 OpenRouter 模型零成本使用 AI 动作

## 场景标签

`AI 助手` `AI 写作` · 领域:对话与助手

## 证据(README 行号)

> L5: ToastBar is a lightweight Windows tray app that pops up an AI-powered action bar whenever you select text, letting y
> L45: - **Bring your own model** - works with OpenAI, OpenRouter (including free models), Ollama, LM Studio, or any OpenA
> L145: The app is a single Rust binary (egui/Win32) with no .NET runtime dependency. Run tests with `cargo test`.

## 星数曲线

```mermaid
xychart-beta
    title "CrowKing63/ToastBar 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-07"]
    y-axis "stars" 51 --> 53
    line [52, 52]
```

2026-12-05 52 → 2026-12-07 52（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `637066269ac4` · [字段定义](../../DATASET.md)*
