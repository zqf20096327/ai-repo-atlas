# EVEngine/EVEngine

⭐ 67 · C++ · NOASSERTION · 推送 2026-11-26 · [GitHub](https://github.com/EVEngine/EVEngine) · [官网](https://evengine.github.io/) · 组织维护 · 中文 README

**AI 可驱动的开源 2D/3D 游戏引擎，供个人开发者快速迭代**

EVEngine 是以 C++20 与 Vulkan 为基础的开源游戏引擎，游戏逻辑用 EveScript（兼容 Squirrel）脚本编写，支持 2D、第三人称 3D 与 HD-2D 混合渲染。游戏开发者下载预编译 SDK 即可运行，无需编译；修改引擎的开发者可从源码构建。内置 40+ 模块（物理、动画、RPG、PixelWorld 物质模拟等），提供脚本/资源热重载、DAP 调试与打包发布。AI 方面提供 MCP 工具（API 查询、错误诊断、截图）与实体几何多视图，供 Agent 观察和操作游戏。采用双许可，商用营收超过门槛需商业授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 下载预编译 SDK 即可开发游戏，无需安装编译工具链
- MCP 工具让 AI Agent 查询脚本 API、诊断错误并截图观察游戏画面
- 脚本与资源热重载，支持 VS Code 调试适配器
- HD-2D、PixelWorld 物质模拟、骨骼动画与 Motion Matching 等内置系统

## 适用场景

- 个人开发者用脚本快速原型化 2D/3D 游戏玩法
- 让 AI Agent 参与游戏运行、观察与调试验证
- 制作 RPG、动作或策略类游戏并打包到桌面/移动平台

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: **EVEngine（Evolutionary Vision Engine）是一个面向快速迭代与人机协作的开源游戏引擎，以 C++20 和 Vulkan 为基础，用 EveScript（兼容 Squirrel）编写游戏逻辑，支持 2
> L17: - **AI 能看到游戏，也能通过接口操作游戏。** 桌面 MCP 工具覆盖脚本 API 查询、错误诊断、状态检查、调试和引擎截图，还提供实体几何多视图、帧缓冲检查与图像拼图，帮助 Agent 根据实际画面定位问题。游戏可以声明操
> L79: > **给游戏开发者**：使用 EVEngine 做游戏**不需要编译引擎**。请直接到官网发布页下载对应平台的预编译 SDK，解压即可开始创作——无需安装 Git、CMake、C++ 编译器或 Vulkan SDK。只有想修改引

## 星数曲线

```mermaid
xychart-beta
    title "EVEngine/EVEngine 星数(近 9 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-25", "2026-12-02"]
    y-axis "stars" 45 --> 69
    line [56, 58, 47, 63, 65, 66, 65, 66, 67]
```

2026-10-30 56 → 2026-12-02 67（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `07fe9a2352af` · [字段定义](../../DATASET.md)*
