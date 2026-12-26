# PengheLiu/DshContextFlow

⭐ 3 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/PengheLiu/DshContextFlow) · [官网](https://pengheliu.github.io/DshContextFlow/) · 个人维护 · 中文 README

**给 agent 交付物做原位批注并把意见回传对话的 DSH 插件**

面向 DSH（DeepSeek Harness）的审阅插件：在 Markdown、PDF、图片、HTML、Word、PPT、Excel 及接入 SDK 的网页上原位标注（划词、圈选、箭头、批注等 12 个工具），标注携带页码、引用原文、锚点与版本号，按页/行/区域聚合为一条结构化消息回传当前 DSH 对话，供 agent 逐条修改。Office 预览依赖 DSH 内置 officeKit（LibreOffice），HTML 预览依赖本机 Chrome；本地优先，不跨设备同步，仅支持 0.x 阶段的 DSH 0.2.2-rc.5 已验证版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 标注锚点自动生成引用/页码/selector，意见与位置绑定
- 一轮意见聚合为一条消息回传当前 DSH 对话
- 七类交付物 + 网页统一为分页+token 文字层模型，交互一致
- 版本绑定：文件更新后旧标注整版归档为历史

## 适用场景

- agent 生成报告/PPT 后逐页圈点批注让 agent 返工
- 审阅 agent 建设的官网页面并跨页收集意见
- 在自家网页中嵌入审阅入口接入 DSH 会话

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L24: **你在交付物上指出的问题，会变成 agent 的下一轮上下文。**
> L49: > **运行环境**：DSH Desktop 或 Web profile（需要 `webServer` 能力）；已在 DSH `0.2.2-rc.5` 上完成七类交付物回归。
> L73: 不是一堆截图，而是一条人能读、agent 能逐条执行的消息：

## 星数曲线

```mermaid
xychart-beta
    title "PengheLiu/DshContextFlow 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5fc3bfb5d3b4` · [字段定义](../../DATASET.md)*
