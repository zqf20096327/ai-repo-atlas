# A1ixiya/AI3D-Studio

⭐ 5 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/A1ixiya/AI3D-Studio) · 个人维护 · 中文 README

**为 DSH 与 Codex 提供参考图拆解、分部分 Blender 程序化建模的插件**

AI3D Studio 是面向 DeepSeek Harness（DSH）与 OpenAI Codex 的 Windows 原生插件，由外层多模态大模型通过 Blender MCP 执行 bpy/几何节点等程序化操作，生成可编辑的三维对象、材质与相机。插件自身不内置生成式 3D 权重，负责能力路由（19 张可检索能力卡）、分阶段状态机（state.json 与哈希事件链）、视觉返工证据门（至少 3 轮、渲染哈希须变化）与可恢复交付。依赖独立安装的 Blender MCP 与支持图像理解的模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 张能力卡经 proc_skill_search 按子任务检索，最多返回一个主选
- 29 个内置 MCP 工具接口（proc_* 通用流程 + MVP + 诊断工具）
- 带前向哈希链的 events.jsonl 状态追踪，旧运行不可被覆盖
- 视觉返工需满足 QA 通过、建模文件 SHA-256 变化与渲染字节差异等硬门

## 适用场景

- 根据参考图在 Blender 中生成可编辑的机甲、航天器等硬表面三维资产
- 概念设计中需要体积、材质、灯光与多视角交付的场景建模
- 风景、氛围、超现实构图等 expressive_scene 类型的三维创作

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L3: **让多模态大模型拆解参考图、智能选择合适的能力、分部分在 Blender 中真正建模。**
> L7: AI3D Studio 是面向 DeepSeek Harness（DSH）与 OpenAI Codex 的 Windows 原生插件。它不把“生成一张 3D 效果图”当作建模，也不调用图像生成 3D 或文本生成 3D 的生成式模型。
> L54: ### 1. 大模型才是建模者

## 星数曲线

```mermaid
xychart-beta
    title "A1ixiya/AI3D-Studio 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-23 3 → 2027-01-01 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `938ff30e36af` · [字段定义](../../DATASET.md)*
