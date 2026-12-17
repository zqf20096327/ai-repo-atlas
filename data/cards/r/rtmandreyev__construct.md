# rtmandreyev/construct

⭐ 216 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/rtmandreyev/construct) · [官网](https://constrvct.dev) · 个人维护

**让 AI agent 把事物研究成可核验、可复用的持久 3D 对象**

面向 AI agent 的工具：agent 对某个事物做分部件研究，写出带真实尺寸、装配与开合方式的描述；Construct 校验该描述并据此构建，同一描述总是得到同一结果。每个部件分别标注尺寸与形状的来源，猜测以确定度深浅显示。对象可组合成世界，并可导出为动画网页、3D 模型、打印件、模型套件、CAD 文件（FreeCAD/STEP）、Blender/Godot/FBX/USD 等形式。提供 Hermes 插件、MCP 服务器、命令行与 skills，仅依赖 Python 标准库和浏览器，无 API key 与内置网络服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分部件描述，逐件标注测量/来源/猜测及其确定度
- 同一描述可复现构建，并导出 Blender、Godot、FBX、USD、FreeCAD/STEP、打印套件
- 提供 Hermes 插件（13 个工具）、MCP 服务器、命令行与 agent skills
- 仅依赖 Python 标准库与浏览器，无 API key、无内置网络服务

## 适用场景

- 让 agent 把我描述的或我拥有的物件变成可把玩、可打印的 3D 模型
- 从一张照片重建街道或广场，做博物馆式的"所知如实"复原
- 为游戏生成带活动铰链、可入 Godot/Unity 的命名部件道具或整关地图
- 给缺失或损坏的零件建模并输出可打印的 CAD 文件

## 场景标签

 · 领域:3D 建模/创意工具

## 证据(README 行号)

> L11: **Construct is a tool for AI agents. It turns everything that can be found out about a thing into one exact,
> L48: - **Construct for Hermes.** A native Hermes plugin. Ask for a thing in plain words and the construct appears live i
> L54: - **Nothing to install.** It needs only Python's standard library and a browser. There are no API keys and no netwo

## 星数曲线

```mermaid
xychart-beta
    title "rtmandreyev/construct 星数(近 21 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 135 --> 221
    line [142, 153, 163, 168, 169, 171, 176, 177, 179, 181, 182, 183, 186, 189, 191, 197, 209, 211, 212, 213, 214]
```

2026-11-18 142 → 2026-12-17 214（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `e24f10e94acb` · [字段定义](../../DATASET.md)*
