# BANTAM-ADMIN/bantam-factory

⭐ 28 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/BANTAM-ADMIN/bantam-factory) · [官网](https://bantam-admin.github.io/bantam-factory/) · 个人维护

**用本地模型或 Codex 跑编码任务与 Blender 场景制作的多 agent 工厂**

Bantam Factory 是一个以本地或 Codex 模型执行编码与创意项目的工具：用户给出任务后可拆分给并行 worker（swarm 模式），检查产出的文件、渲染与测试结果。核心机制包括：Factory Studio 在离线浏览器中构建并测试 web 项目、可选 Blender 工具生成可编辑场景、`:swarm` 命令组织多个本地 agent、Jev 模式接入 DiffusionGemma 作为本地决策引擎（需 NVIDIA GPU 约 22GB 空闲与 vLLM）、REA 逆向工程插件（可选、不捆绑）。代码在沙箱运行，工具调用按 JSON Schema 校验。通过 npm 从源码安装运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- swarm 模式将任务拆分给并行本地 agent，可设 2-8 个槽位并监控 token 速度
- 支持本地 Qwen 与云端 Codex 账号两种推理来源，本地 GPU 忙时可切云
- Jev 模式用 DiffusionGemma 提供毫秒级校准概率判断，输出校准分数与置信度
- Factory Studio 在离线浏览器构建并测试 web 项目，可选 Blender 场景生成

## 适用场景

- 让多个本地模型并行处理解析器补测试等代码任务
- 从一段文字描述生成 Blender 场景并迭代渲染检查
- 本地 GPU 被占用时改用 Codex 账号推理继续工作
- 对 ROM、可执行文件等做 AI 辅助逆向工程分析

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: Bantam Factory runs coding and creative projects with local models or Codex.
> L26: - **Factory Studio** builds and playtests web projects in an offline browser. Its
> L129: ## 🧠 Jev Mode (new in 2.0)

## 星数曲线

```mermaid
xychart-beta
    title "BANTAM-ADMIN/bantam-factory 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 15 --> 29
    line [16, 17, 24, 26, 27, 28, 28]
```

2026-12-02 16 → 2027-01-01 28（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `796a95ffe870` · [字段定义](../../DATASET.md)*
