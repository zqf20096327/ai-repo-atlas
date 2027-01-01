# OptiGTO/ForceLookupAI

⭐ 5 · Swift · MIT · 推送 2026-12-14 · [GitHub](https://github.com/OptiGTO/ForceLookupAI) · 个人维护

**把 macOS Force Click 变成由本地 AI CLI 支持的即时查询弹窗**

面向 macOS 用户的 Force Click（重按触控板）触发的 AI 查询工具：通过 CGEventTap 检测重按事件，三层提取上下文（选中文本、光标词与所在句、可选设备端 Vision OCR），将提示词交由用户已安装的 AI CLI（如 claude、ollama、gemini 或自定义脚本）执行，在原生 NSPanel 弹窗中以流式 Markdown 展示结果。内置 EN/KO 双语切换与动作预设，支持逐应用排除列表与全局快捷键。要求 macOS 14+、Force Touch 触控板及至少一个 CLI 工具，通过 git clone 与 bundle.sh 脚本构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CGEventTap 检测 Force Click，含 Stage 1 压力阈值与触觉反馈
- 三层上下文提取：选中文本、光标词+句子、可选 Vision OCR
- providers.json 可插拔 CLI 引擎，支持 argTemplate/stdin/tempFile 输入与流式输出解析
- 原生 AppKit/SwiftUI 构建，无需完整 Xcode

## 适用场景

- 选中网页或代码中的词句，重按后即时翻译或解释
- 在 Chrome、VS Code、Electron 应用内使用原生 Look Up 不生效的查询
- 复用已有的 CLI 订阅或本地模型而无需额外 API key

## 场景标签

 · 领域:桌面效率工具

## 证据(README 行号)

> L5: Turn macOS **Force Click** (deep trackpad press) into an instant AI lookup popover backed by **any local AI CLI** — 
> L25: - **Pluggable CLI Provider Engine (`~/.config/forcelookup/providers.json`)**

## 星数曲线

```mermaid
xychart-beta
    title "OptiGTO/ForceLookupAI 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-18", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-13 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `19238862571e` · [字段定义](../../DATASET.md)*
