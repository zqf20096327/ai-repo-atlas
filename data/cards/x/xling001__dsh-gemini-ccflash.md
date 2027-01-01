# xling001/dsh-gemini-ccflash

⭐ 3 · MIT · 推送 2026-12-26 · [GitHub](https://github.com/xling001/dsh-gemini-ccflash) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供三套零代码智能体底板预设**

面向 DeepSeek Harness (DSH) 的三套智能体预设（标准/PTC/轻量），纯声明配置（cordis.patch.yml/.dshpreset），零 JS 运行时代码、不 shadow 工具定义，保留 Plan Mode、PTC TypeScript SDK、spill 落盘与长期记忆等原生能力，并针对 1M/128k 上下文 Flash 级模型调校压缩参数。提供插件一键安装、预设导入与手动 YAML 合入三种安装方式，附冒烟验收步骤。仅适用于 DSH 0.2.2-rc.5 目标验证环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标准/PTC/轻量三套底板，覆盖软件工程、程序化工具调用与轻问答场景
- 零 JS 运行时代码，不注入钩子、不 shadow 工具定义
- 完整保留 Plan Mode 与 PTC 动态 TypeScript SDK
- PTC 版含审批超时防护（timeoutMs 600000）与副作用提醒

## 适用场景

- 给 DSH 换一套开箱即用的智能体底板预设
- 在 PTC 模式下做并行程序化工具调用
- 以三套底板为母版衍生领域专精预设

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: 一套为 DeepSeek Harness (DSH) 打造的**零代码三底板智能体预设**（标准 / PTC / 轻量），面向 1M / 128k 上下文 Flash 级与旗舰通用模型调校。
> L15: - **零 JS 运行时代码**：不注入自定义钩子，不 shadow 工具定义，无内核升级破坏风险
> L16: - **完整保留 DSH 原生能力**：`complete: false` + `prefix`/`suffix` 双槽位，完整保住 Plan Mode（`plan:policy`）、PTC 动态 TypeScript SDK（`

## 星数曲线

```mermaid
xychart-beta
    title "xling001/dsh-gemini-ccflash 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 3, 3]
```

2026-12-06 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `651cf1be54ca` · [字段定义](../../DATASET.md)*
