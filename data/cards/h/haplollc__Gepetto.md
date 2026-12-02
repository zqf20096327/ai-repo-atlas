# haplollc/Gepetto

⭐ 44 · Swift · MIT · 推送 2026-11-06 · [GitHub](https://github.com/haplollc/Gepetto) · 个人维护

**iOS/macOS 浏览器 agent 库：小模型驱动真实 WKWebView，人可随时接管**

Swift Package 形式的浏览器自动化 agent 库，面向 iOS/macOS 开发者。由符合 GepettoAIEngine 协议的模型（llama.cpp、MLX、Apple Foundation Models 或任意 HTTP API）逐步读取页面元素、输出 JSON 动作并驱动真实 WKWebView。提供 SwiftUI 面板展示光标、时间线与暂停/接管/停止控件；密码、卡号等敏感字段不进入模型，购买/发送/删除类动作默认先经人批准，验证码与支付表单自动移交用户。需 Swift 5.9、Xcode 15+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型逐步读取页面元素并以 JSON 选择动作，驱动真实 WKWebView
- 人可随时暂停或接管页面，接管摘要只按标签报告字段、不含输入值
- 敏感动作（购买/发送/删除）默认需人批准，账户变更默认阻断
- 支持 Apple Foundation Models 及 llama.cpp/MLX/HTTP API 等自定义引擎

## 适用场景

- 在 iOS/macOS 应用中嵌入能自动浏览网页的 agent
- 让 agent 填表、跨站调研并在登录/支付时交接给用户
- 基于小模型在设备端运行浏览器任务，数据不出设备

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L2: A browser agent for iOS and macOS that a person can take over at any time, driving a real WKWebView with small on-de
> L37: Gepetto drives a real `WKWebView` from one sentence. Each step the model reads the page as a short numbered list of
> L77: `model` is anything that conforms to `GepettoAIEngine`, one streaming function. It works with llama.cpp, MLX, Apple

## 星数曲线

```mermaid
xychart-beta
    title "haplollc/Gepetto 星数(近 5 点)"
    x-axis ["2026-10-28", "2026-10-30", "2026-11-08", "2026-11-28", "2026-12-02"]
    y-axis "stars" 39 --> 45
    line [40, 41, 43, 44, 44]
```

2026-10-28 40 → 2026-12-02 44（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `6771acb63325` · [字段定义](../../DATASET.md)*
