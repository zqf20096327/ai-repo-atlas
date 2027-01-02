# LSP-Game-Studio/dream-engine

⭐ 10 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/LSP-Game-Studio/dream-engine) · [官网](https://wuxia2.lspstudio.app) · 个人维护 · 中文 README

**供 AI 编码代理驱动的 WebGPU 风格化 3D 网页游戏工具箱**

TypeScript 编写的 WebGPU 工具箱，用于风格化 3D 网页游戏，设计目标是让 AI 编码代理能够构建游戏并自检结果。无编辑器、无构建步骤：游戏即 TypeScript 加数据文件，包直接导出源码，以 git 子模块方式挂载即可实时生效。为代理循环提供机制：pnpm check 约 780 个单元测试做正确性判定，tools/shot 用 headless Chrome 截图并输出 JSON，动画与角色用姿态描述语言和程序化人体生成，UI 暴露可查询的数据树。不含物理、音频、网络与规则内核。MIT 许可，源自单人用 AI 代理开发的武侠动作 RPG。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无编辑器/无构建步骤：游戏为 TypeScript 加数据，编辑即生效
- pnpm check 类型检查加约 780 个单元测试的秒级正确性判定
- tools/shot 截图自检：输出 ready/error/控制台消息的 JSON，代理可读图
- 程序化动画与角色：姿态描述语言、IK、buildMannequin 标准骨架人体

## 适用场景

- 让 AI 编码代理从零构建风格化 3D 网页游戏
- 代理在命令行迭代游戏开发并通过截图与测试自检
- 用 ComfyUI 脚本化生成角色、贴图、音频等游戏资产
- 同一渲染器在卡通与 PBR 两种画面风格间混用

## 场景标签

 · 领域:游戏开发/WebGPU 工具箱

## 证据(README 行号)

> L5: A WebGPU toolbox for stylized 3D web games, designed so that an AI coding agent can build a game with it and check i
> L9: ## Why "AI-native"

## 星数曲线

```mermaid
xychart-beta
    title "LSP-Game-Studio/dream-engine 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-24", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 11
    line [4, 6, 8, 10, 10]
```

2026-12-14 4 → 2027-01-02 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 low · 依据 README sha `4c1211f1d87b` · [字段定义](../../DATASET.md)*
