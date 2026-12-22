# DmitryNekrasov/ai-code-completion-idea-plugin

⭐ 19 · Kotlin · MIT · 推送 2026-11-29 · [GitHub](https://github.com/DmitryNekrasov/ai-code-completion-idea-plugin) · 个人维护

**IntelliJ IDEA 插件：调用本地 Ollama 模型做内联代码补全**

IntelliJ 平台插件，将本地 Ollama 模型接入编辑器内联补全：光标处显示灰色建议文本，Tab 接受。请求管线包含触发位置过滤、150ms 防抖与请求取消、前后文截取以适配 4096 token 上下文、相同上下文的建议缓存、Ollama fill-in-the-middle API 调用与后处理（去重复、按接受率缩短建议），并统计展示/接受次数与响应时间。状态栏显示 Ollama 连接状态，设置项为服务器 URL 与模型名，默认 codellama:7b-code。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 Ollama /api/generate 的 fill-in-the-middle 内联补全
- 防抖、请求取消与提示缓存以减少重复生成
- 相同上下文命中缓存直接复用建议
- 统计展示/接受次数与模型响应时间

## 适用场景

- 在 IDEA 中获得不经云端的本地代码补全
- 使用 codellama、qwen2.5-coder 等支持 FIM 的本地模型补全代码
- 查看个人补全接受率与模型响应统计

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Implementation of IntelliJ IDEA code completion plugin using a local LLM.
> L7: The plugin shows inline code completion suggestions from a local Ollama model. A suggestion appears as gray text at 

## 星数曲线

```mermaid
xychart-beta
    title "DmitryNekrasov/ai-code-completion-idea-plugin 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-23 19 → 2026-12-22 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8180ac33b372` · [字段定义](../../DATASET.md)*
