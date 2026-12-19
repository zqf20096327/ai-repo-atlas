# BANTAM-ADMIN/bantam-factory

⭐ 26 · JavaScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/BANTAM-ADMIN/bantam-factory) · [官网](https://bantam-admin.github.io/bantam-factory/) · 个人维护

**用本地模型或 Codex 跑编码、Web 测试与 Blender 场景制作**

Bantam Factory 是一个以 CLI 与 Factory Studio 形式运行的工作编排工具：将任务拆分给并行本地代理（swarm 模式），检查其交付的文件、渲染与测试结果。支持编码、网页应用构建与试玩、Blender 场景建模/装配/动画/渲染；可选用本地模型（Qwen 工作器）或 Codex 账号推理，Jev 模式提供本地决策引擎，REA 为可选逆向工程附加组件。安装需 Node.js，通过 npm 启动；Jev 模式要求约 22GB 显存的 NVIDIA GPU 与 vLLM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- swarm 模式将一个会话中的任务拆分给多个本地代理并行执行
- 支持本地 Qwen 工作器与 Codex 账号推理两种模型来源
- Jev 模式提供带校准概率的本地决策引擎（DiffusionGemma）
- 可选 REA 附加组件用于 ROM/可执行文件/Electron 应用的逆向分析

## 适用场景

- 用并行本地代理完成代码修复与测试补充
- 在离线浏览器中构建并试玩 Web 项目
- 用模型生成 Blender 场景建模代码与动画
- 通过 Codex 云端推理在本地 GPU 占用时继续工作

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Bantam Factory runs coding and creative projects with local models or Codex.
> L26: - **Factory Studio** builds and playtests web projects in an offline browser. Its

## 星数曲线

```mermaid
xychart-beta
    title "BANTAM-ADMIN/bantam-factory 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-19"]
    y-axis "stars" 15 --> 27
    line [16, 17, 24, 26, 26]
```

2026-11-20 16 → 2026-12-19 26（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3efa6c047eed` · [字段定义](../../DATASET.md)*
