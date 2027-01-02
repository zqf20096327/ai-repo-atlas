# EVEngine/EVEngine

⭐ 73 · C++ · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/EVEngine/EVEngine) · [官网](https://evengine.github.io/) · 组织维护 · 中文 README

**供开发者与 AI 协作驱动的脚本化开源游戏引擎**

面向个人开发者与小团队的开源游戏引擎，用 C++20/Vulkan 实现引擎本体，游戏逻辑用兼容 Squirrel 的 EveScript 编写，支持 2D、第三人称 3D 与混合 2D/3D。游戏开发者无需编译，从发布页下载预构建 SDK 解压即用；引擎通过 MCP 工具向 AI 代理暴露脚本 API 发现、运行时检查、调试与引擎渲染截图等接口，支持热重载、DAP 调试、`eve zip`/`eve package` 打包发布，覆盖 Windows/Linux/macOS/Android/iOS 六个平台。注意运行需 Vulkan 驱动，SDK 按平台独立分发且版本须匹配。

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

- 通过桌面 MCP 工具让 AI 代理查看并操作游戏（脚本 API、运行时检查、引擎截图）
- EveScript 脚本起步工作流与脚本/资源热重载，无需编译引擎
- 40+ 内置模块：tilemap、Box2D/Box3D 物理、骨骼动画、RPG、像素沙盒模拟等
- HD-2D 将 2D tilemap 挤出为 3D 地形并放置面向相机的带深度阴影精灵

## 适用场景

- 用脚本从零制作 2D 或第三人称 3D 游戏
- 让 AI 代理在真实运行环境中试玩游戏并诊断视觉输出
- 在游戏运行中实时编辑、调试并热重载逻辑与资源
- 打包发布到桌面与移动平台

## 场景标签

 · 领域:游戏开发/游戏引擎

## 证据(README 行号)

> L17: **EVEngine (Evolutionary Vision Engine) is an open-source game engine built for fast iteration and collaboration be
> L25: - **AI can see the game and operate it through explicit interfaces.** Desktop MCP tools cover script API discovery,
> L51: > **For game developers:** you do **not** need to compile EVEngine. Download the prebuilt SDK for your platform fro

## 星数曲线

```mermaid
xychart-beta
    title "EVEngine/EVEngine 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 66 --> 73
    line [67, 68, 69, 70, 72, 72]
```

2026-12-04 67 → 2027-01-02 72（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `8849541c618e` · [字段定义](../../DATASET.md)*
