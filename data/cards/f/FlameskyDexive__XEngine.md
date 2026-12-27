# FlameskyDexive/XEngine

⭐ 37 · C# · MIT · 推送 2026-12-26 · [GitHub](https://github.com/FlameskyDexive/XEngine) · 个人维护 · 中文 README

**面向开发者与 AI Agent 的纯 C# 开源 2D/3D 游戏引擎**

运行时、编辑器与工具链一体化的实时 2D/3D 引擎，纯 C# 编写，基于 .NET 11 / CoreCLR，MIT 许可。采用 GameObject + MonoBehaviour 组件模型与场景/Inspector 等编辑器视图，资产全部为可 git diff 的文本格式。内核内置 MCP：127 个离线宿主工具与 20+ 编辑器运行时工具，供 AI Agent 读写场景、资产与代码、运行工程并截图验证。提供 Windows 安装包、Linux/macOS 压缩包与预构建 Android Runtime；部分子系统（Metal、iOS、HarmonyOS 验收）仍在进行中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 内核内置 MCP 双通道：127 个离线宿主工具 + 20+ 编辑器运行时工具，带风险分级与 dryRun 预览
- 单一 RHI 支持 D3D12/Vulkan/OpenGL/Metal/WebGPU/WebGL2 六种后端
- 场景、prefab、shader graph 等资产均为可 diff 的文本格式
- 47 个创作技能（skills）随 cli/skills/ 提供

## 适用场景

- 用组件模型开发并导出 Windows/Android 游戏
- 通过 MCP 客户端让 AI Agent 读取和编辑场景与资产
- 在同一引擎中维护 2D 骨骼动画与 3D 大世界项目

## 场景标签

 · 领域:游戏开发/引擎

## 证据(README 行号)

> L31: XEngine is an **open source, MIT-licensed real-time 2D/3D engine** — runtime, editor and toolchain —
> L39: - **The engine is designed for AI agents as first-class users.** MCP is built into the kernel, not
> L57: - 🤖 **AI-native by design** — dual MCP channels: 127 offline host tools (125 in game-project edition,

## 星数曲线

```mermaid
xychart-beta
    title "FlameskyDexive/XEngine 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-12-26 37 → 2026-12-27 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `851895fa584e` · [字段定义](../../DATASET.md)*
