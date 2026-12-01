# Kai-Jungsthoefel/SOMA

⭐ 582 · TypeScript · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/Kai-Jungsthoefel/SOMA) · [官网](https://somacad.app/) · 个人维护 · 中文 README

**与编码 agent 协作设计参数化 3D 模型的桌面 CAD 应用**

面向 maker 和爱好者的桌面 CAD 应用：用户描述或手绘草图，AI agent 用 CadQuery 编写 Python 代码生成参数化模型，SOMA 实时重建并在 3D 视图中展示，用户点击、测量、在视图上标注反馈后 agent 迭代修改。内置 SOMA AI（可用 ChatGPT/Copilot 订阅或各家 API key），也支持在终端运行 Claude Code、Codex CLI、Gemini CLI 等任意 CLI agent，并提供 MCP 服务器供外部 agent 驱动。打包 Python、CadQuery、Git 和 CalculiX，支持 FEM 分析、装配爆炸、动画、技术图纸，导出 STL/3MF/STEP 等格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型即代码：agent 编写 CadQuery Python 代码，每次修改实时重建 3D 视图
- 三种 agent 接入方式：内置 SOMA AI、终端内 CLI agent、外部 agent 经 MCP 服务器驱动
- 内置 FEM 分析（CalculiX）、悬垂与壁厚检查、动画渲染与技术图纸生成
- 导出 STEP/STL/3MF/DXF，支持标准件库与 STEP 采购件导入

## 适用场景

- 为 3D 打印项目快速生成外壳、支架、固定件等参数化零件
- 不懂 CadQuery 但需要定制结构件的爱好者，通过对话描述需求获得模型
- 在模型上点选、测量、画图标注后让 agent 迭代修改直至合适
- 对模型做 FEM 强度分析和悬垂、壁厚等打印可行性检查

## 场景标签

`代码生成` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **Solid Object Modeling with Agents.** A desktop app for designing parametric 3D models together with an AI agent.
> L9: You tell the agent what you need. It writes the model as Python code with CadQuery, SOMA builds it and shows the res
> L17: SOMA brings its own agent, SOMA AI: a chat next to the model, no coding agent needed. Describe the part in your own

## 星数曲线

```mermaid
xychart-beta
    title "Kai-Jungsthoefel/SOMA 星数(近 28 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 358 --> 602
    line [378, 394, 406, 415, 427, 434, 439, 464, 472, 474, 475, 477, 480, 482, 489, 490, 493, 494, 496, 498, 501, 533, 564, 571, 576, 579, 582, 582]
```

2026-10-27 378 → 2026-12-01 582（+204）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d7dc0e67bfea` · [字段定义](../../DATASET.md)*
