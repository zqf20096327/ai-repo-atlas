# harentius/GrammifyAI

⭐ 27 · Swift · MIT · 推送 2026-12-12 · [GitHub](https://github.com/harentius/GrammifyAI) · 个人维护

**macOS 菜单栏语法检查助手，任意应用内快捷键改写文本**

运行在 macOS 菜单栏的原生写作助手：任意应用中选中文本按 ⌘+U 调用 LLM 校对，浮窗中展示词级 diff 与错误分类徽章，回车即可原位替换。通过两层 Accessibility API 加剪贴板兜底覆盖原生、Electron 与 canvas 应用；错误按通用及德/英语专属类别本地统计，支持按时间与类型筛选并导出 CSV。BYOK 模式直连 OpenAI 兼容端点或本地 Ollama/LM Studio，无中转服务器；要求 macOS 14.5+ 并授予辅助功能权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意应用内 ⌘+U 触发、词级 diff、回车原位替换
- 支持任意 OpenAI 兼容端点及 Ollama/LM Studio 本地模型
- 错误分类统计（含德语格/性/动词位置、英语冠词/时态）与 CSV 导出
- 自定义写作提示词，JSON 格式与错误分类自动保护

## 适用场景

- 在 Google Docs、VS Code、Slack 等应用里随写随校
- 学习德语/英语时追踪反复出现的语法错误
- 用本地模型离线校对，文本不出本机

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8: **Minimalist, native macOS menu bar grammar checker and writing assistant that works in any app, any language, and w
> L10: Select text anywhere on macOS, press `⌘ + U`, review the word-level diff and categorized grammar mistakes in a floa
> L35: * **Any OpenAI-Compatible or Local LLM:** Defaults to OpenAI (`gpt-4o-mini`), or point it to **Ollama**, **LM Studi

## 星数曲线

```mermaid
xychart-beta
    title "harentius/GrammifyAI 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-13", "2026-12-24"]
    y-axis "stars" 25 --> 28
    line [26, 27, 27]
```

2026-11-25 26 → 2026-12-24 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ff33a975aa40` · [字段定义](../../DATASET.md)*
