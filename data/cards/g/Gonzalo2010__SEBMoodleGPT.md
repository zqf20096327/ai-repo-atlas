# Gonzalo2010/SEBMoodleGPT

⭐ 3 · C# · MPL-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Gonzalo2010/SEBMoodleGPT) · 个人维护

**内嵌 AI 答题功能的修改版 Safe Exam Browser，自动解答 Moodle 测验**

该项目将 Chrome 扩展 MoodleGPT 的功能以 JavaScript 形式注入修改后的 Safe Exam Browser，检测到 Moodle 测验页面后可自动作答，支持单选、多选、下拉、自由文本、数值、Atto 编辑器及带图题目等多种题型。用户安装时选择模型并填入 API key，通过 Ctrl+点击触发、松开即中止，并带三连 Ctrl 的永久停用开关。提供 Windows 安装包，也可用 Visual Studio 2022 与 .NET Framework 4.8 手动编译。声明仅用于网络安全教育目的。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将答题功能以 JavaScript 嵌入 SEB，无需浏览器扩展
- 支持 Claude、GPT-4o、Gemini 多系列模型，安装时选择并配置 API key
- 覆盖 7 类题型：单选/多选/下拉排序/自由文本/数值/Atto 编辑器/图片题
- Ctrl 按住触发、松开中止、三连 Ctrl 永久停用的开关机制

## 适用场景

- 在 SEB 环境中对 Moodle 测验页面自动作答
- 以网络安全教育视角研究考试浏览器与 AI 注入的攻防

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  Safe Exam Browser modificado con IA integrada para resolver quizzes de Moodle.
> L17: Este proyecto combina ambos: la funcionalidad de MoodleGPT se inyecta directamente dentro de SEB como JavaScript em
> L19: ## Modelos soportados

## 星数曲线

```mermaid
xychart-beta
    title "Gonzalo2010/SEBMoodleGPT 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-13"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-13 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `5470ed0927b7` · [字段定义](../../DATASET.md)*
