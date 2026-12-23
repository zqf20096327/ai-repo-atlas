# Ronitdoes/oracle-course-automation

⭐ 14 · Python · 推送 2026-10-12 · [GitHub](https://github.com/Ronitdoes/oracle-course-automation) · 个人维护

**Windows 桌面应用：AI 自动完成 Oracle Academy 课程到 100%**

基于 Playwright 驱动浏览器的 Windows 桌面应用（PySide6 构建），用户登录 Oracle Academy 后按 Start 即可自动逐节完成课程、期中与期末测验，由 Gemini、Groq 或 OpenAI 之一回答题目并跟踪进度直至全部 100%。提供 Run/History/Settings 三页界面，支持备用 API key 自动切换、Dry run 试运行、人工审批与记忆已完成章节避免重复。仅支持部分题型，遇到无法读取的题型需手动作答。安装包未签名，SmartScreen 会提示，需手动放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Playwright 驱动浏览器自动完成课程测验并跟踪进度
- 支持 Gemini/Groq/OpenAI 三种 provider，自动填充模型
- 备用 API key 自动切换，key 仅存本地不上传
- Run/History/Settings 三页界面，含 Dry run 与人工审批选项

## 适用场景

- 自动完成 Oracle Academy 课程与测验到 100%
- Dry run 模式先演练不实际点击
- 记录历史运行步骤以便回查

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Browser Agent is a Windows app that works through your Oracle Academy courses for you. It opens your classes, answer
> L26: 1. **Provider** — pick `gemini`, `groq`, or `openai`. The app fills in the model by itself.

## 星数曲线

```mermaid
xychart-beta
    title "Ronitdoes/oracle-course-automation 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-21 14 → 2026-12-23 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ff6fad3506dc` · [字段定义](../../DATASET.md)*
