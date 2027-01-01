# L-Villcent/tideglow

⭐ 5 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/L-Villcent/tideglow) · 个人维护

**为任意 LLM 聊天/Agent 提供生成式 UI 的前端库**

面向聊天应用与 Agent 开发者的生成式 UI 库：模型在段落之间生成代码，库在代码生成过程中实时渲染为图表、计划、表单、食谱、流程图等可交互界面，全部在沙箱中运行于聊天内。使用方式是在系统提示词中注入约 7,000 token 的固定指南，并把已有对话文本传入渲染器；提供 50+ 内置组件，超出部分由模型以 SVG 绘制，也支持自定义组件。不依赖特定模型或框架，自定义 Markdown 渲染器、样式与存储通过选项接入。含独立无依赖的 @tideglow/light 打字动效包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型生成代码实时渲染为聊天内可交互 UI（generative UI）
- 50+ 内置组件，模型也可自绘 SVG 组件，支持自定义组件
- 代码在 WASM 引擎 + worker + 沙箱 frame 内运行，无网络/存储/页面访问
- @tideglow/light 无依赖打字动效包，可单独使用

## 适用场景

- 为自建聊天应用添加生成式 UI 能力
- 让 Agent 输出可交互的表单/图表/计划而非纯文本
- 在沙箱中安全展示模型生成的界面代码

## 场景标签

 · 领域:前端/UI/LLM应用开发

## 证据(README 行号)

> L5:  For chat apps and agents. Any model, any framework.
> L11: The model writes a little code between its paragraphs. Tideglow draws it while it is still being written: charts, p

## 星数曲线

```mermaid
xychart-beta
    title "L-Villcent/tideglow 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-30 4 → 2027-01-01 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `727526963723` · [字段定义](../../DATASET.md)*
