# rtmandreyev/construct

⭐ 230 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/rtmandreyev/construct) · [官网](https://constrvct.dev) · 个人维护

**给 AI agent 用的持久可编辑 3D 物体构造与世界观搭建工具**

Construct 是面向 AI agent 的工具：agent 对一个物件做分部件研究并写出结构化描述，Construct 校验该描述并构建出一致的 3D 物体，每个部件标注尺寸来源是实测、参照还是推测。多个 construct 可组合成 world（房间、街道、游戏关卡），每个部件保持独立可移动、导出、复用。输出形式包括带命名部件和活动关节的 3D 模型、Blender/Godot/FreeCAD/STEP 文件、打印件、模型套件、网页可视化与影片。以 Hermes 插件、MCP server、CLI 与 skills 形式提供，仅需 Python 标准库与浏览器，无内置 API key 与网络服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 写描述、Construct 校验并确定性构建，同描述同结果
- 每个部件分别标注尺寸与形状的已知程度（实测/参照/推测）
- 单张照片可零样本生成整个场景，且场景内各 construct 仍可独立操作
- 提供 MCP server、Hermes 插件（13 个工具）、CLI 与开放 construct 数据库（84 个构造、5 个世界）

## 适用场景

- 用照片为自己拥有的物品建立可量测的 3D 数字副本
- 为游戏引擎生成带活动铰链、真实尺寸的场景道具或整个关卡
- 为缺失或损坏的零件生成可打印的替代件与 CAD 文件
- 为博物馆或档案制作标注证据来源的历史建筑复原模型

## 场景标签

 · 领域:3D 建模/AI agent 工具

## 证据(README 行号)

> L11: **Construct is a tool for AI agents. It turns everything that can be found out about a thing into one exact,
> L48: - **Construct for Hermes.** A native Hermes plugin. Ask for a thing in plain words and the construct appears live i
> L54: - **Nothing to install.** It needs only Python's standard library and a browser. There are no API keys and no netwo

## 星数曲线

```mermaid
xychart-beta
    title "rtmandreyev/construct 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 177 --> 234
    line [181, 182, 183, 186, 189, 191, 197, 209, 211, 212, 213, 214, 216, 218, 219, 220, 221, 224, 226, 230]
```

2026-12-01 181 → 2026-12-30 230（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ab77b18f46f9` · [字段定义](../../DATASET.md)*
