# FlameskyDexive/XEngine

⭐ 40 · C# · MIT · 推送 2026-12-27 · [GitHub](https://github.com/FlameskyDexive/XEngine) · 个人维护 · 中文 README

**纯C#开源2D/3D游戏引擎，内置MCP供AI agent读写工程**

基于 .NET 11 的开源 MIT 实时 2D/3D 游戏引擎，包含运行时、编辑器与工具链，采用 GameObject+MonoBehaviour 组件模型。核心机制：内核内置 MCP 工具面（127 个离线 host 工具 + 20+ 编辑器运行时工具），带四级风险分级、dryRun 预览与来源日志，供 agent 读取/编辑场景、资源、动画图与代码并运行验证；场景、prefab、shader graph 等资源均为可 diff 的文本。支持 7 种图形后端与 Windows/Linux/macOS/Android 等平台（部分平台进行中）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内核内置 MCP：127 个离线 host 工具 + 20+ 编辑器运行时工具，带风险分级与 dryRun
- 资源全部为可 git diff 的文本格式，agent 可安全编辑
- 单 RHI 抽象下 7 种图形后端（D3D12/D3D11/Vulkan/OpenGL/Metal/WebGPU/WebGL2）
- 约 63 万行第一方 C#，38 个内置包

## 适用场景

- 用组件式工作流开发 2D/3D 游戏并导出多平台
- 让 AI agent 通过 MCP 读取并编辑场景、资源与代码
- 需要可完整阅读源码的游戏引擎项目

## 场景标签

 · 领域:游戏开发/引擎

## 证据(README 行号)

> L31: XEngine is an **open source, MIT-licensed real-time 2D/3D engine** — runtime, editor and toolchain —
> L39: - **The engine is designed for AI agents as first-class users.** MCP is built into the kernel, not

## 星数曲线

```mermaid
xychart-beta
    title "FlameskyDexive/XEngine 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 36 --> 41
    line [37, 40]
```

2026-12-26 37 → 2026-12-28 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4d17b8919d2b` · [字段定义](../../DATASET.md)*
