# anslmC/answersense-forms

⭐ 11 · TypeScript · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/anslmC/answersense-forms) · [官网](https://answersense.pages.dev) · 个人维护

**面向 Google Forms 的 AI 答题与自动填写浏览器扩展**

Chromium 浏览器扩展，对支持的 Google Forms 页面逐页工作：发现当前页、用 AI 生成答案、填写受支持的控件，用户可审阅编辑后自行提交。需要用户自行配置 Gemini 或 NVIDIA 的 API key，逐页生成、逐页确认，通过浏览器扩展的浮层界面操作。支持开发者从源码构建扩展，使用 Node.js/npm 工作流。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 生成答案并自动填写 Google Forms 控件
- 支持 Google Gemini 与 NVIDIA 两类 API 提供方，多模型可选
- 生成后由用户审阅编辑，提交由用户手动完成
- 提供源码构建流程与测试、类型检查、格式化工具链

## 适用场景

- 快速填写问卷或表单类 Google Forms 页面
- 逐页生成答案并在提交前人工核对
- 使用自己的 Gemini/NVIDIA API key 控制调用

## 场景标签

 · 领域:浏览器扩展/办公自动化

## 证据(README 行号)

> L3: AnswerSense: Forms is a Chromium browser extension that helps answer supported Google Forms pages with AI. It works 
> L7: AnswerSense currently supports Google Gemini and NVIDIA. Gemini is the easiest recommended starting point. The avail

## 星数曲线

```mermaid
xychart-beta
    title "anslmC/answersense-forms 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-04 10 → 2026-12-07 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f5fcf7287983` · [字段定义](../../DATASET.md)*
