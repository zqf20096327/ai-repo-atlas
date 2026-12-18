# rtmandreyev/construct

⭐ 216 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/rtmandreyev/construct) · [官网](https://constrvct.dev) · 个人维护

**给 AI agent 用的可持久编辑 3D 构件生成与构建工具**

Construct 是面向 AI agent 的工具：agent 根据描述或照片研究某物体并写出构件描述（命名零件、真实尺寸、装配与开合方式、每处的已知程度），Construct 校验该描述并确定性地构建出同一结果。构件可组合成世界，可导出为网页动画、带关节的 3D 模型、打印件、模型套件、CAD 文件（FreeCAD/STEP）或 Blender/Godot/Unity/Unreal 使用的格式。仅依赖 Python 标准库与浏览器，无 API key 与内置网络服务，提供 MCP server、命令行、skills 与 Hermes 插件。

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

- agent 写描述、Construct 校验并确定性构建，同一描述结果一致
- 单张照片零样本生成地点世界，构件可逐个拆出复用
- 导出 Blender/Godot/FBX/USD/FreeCAD/STEP 等格式
- 无需安装：仅 Python 标准库与浏览器，无 API key

## 适用场景

- 把照片或文字描述变成可旋转、可复用的 3D 构件
- 为游戏引擎生成带工作铰链的道具或整个关卡
- 3D 打印缺失零件或制作自己的模型套件
- 博物馆/档案做标注证据来源的历史复原

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L11: **Construct is a tool for AI agents. It turns everything that can be found out about a thing into one exact,
> L48: - **Construct for Hermes.** A native Hermes plugin. Ask for a thing in plain words and the construct appears live i
> L54: - **Nothing to install.** It needs only Python's standard library and a browser. There are no API keys and no netwo

## 星数曲线

```mermaid
xychart-beta
    title "rtmandreyev/construct 星数(近 21 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 147 --> 222
    line [153, 163, 168, 169, 171, 176, 177, 179, 181, 182, 183, 186, 189, 191, 197, 209, 211, 212, 213, 214, 216]
```

2026-11-19 153 → 2026-12-18 216（+63）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `69dd3a00f0f5` · [字段定义](../../DATASET.md)*
