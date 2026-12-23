# nagisanzenin/INIT-Agent

⭐ 28 · Rust · Apache-2.0 · 推送 2026-11-11 · [GitHub](https://github.com/nagisanzenin/INIT-Agent) · [官网](https://initlabs.si) · 个人维护

**可自我改写 harness 的编码 agent，Root 进程负责校验与回滚**

INIT 是一个编码 agent，允许模型在任务进行中修改自身 harness——提示词、工具、循环乃至编译后的 Rust 核心；不可变部分是独立进程 Root，它校验每次变更、写入签名日志并可回滚。核心变更走五步流程：分支上编辑副本、G0–G3 门禁（构建/测试/自举）、热切换、密封测试或伤害信号观察、回滚。提供 macOS 安装包一键脚本，Linux x86_64 为实验性，Windows 未支持。0.6 版为 research preview。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 模型可在任务中改写自身 harness，含编译 Rust 核心
- 不可修改的 Root 进程：校验变更、签名日志、可回滚
- G0–G4 五道门禁与热切换（ADR-001），失败时现场进程不停
- 工作区模式限制读写范围，密钥仅存于 Root 不经手 agent

## 适用场景

- 让编码 agent 的脚手架随模型能力一起演化
- 需要每次自修改可校验、可回滚的实验环境
- 研究 frontier 模型在自改 harness 下的表现（README 征集结果）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: INIT is a coding agent that rewrites its own harness while it works. The harness is everything around the model: pro
> L54: INIT 0.6 is a research preview.

## 星数曲线

```mermaid
xychart-beta
    title "nagisanzenin/INIT-Agent 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-12-05", "2026-12-13", "2026-12-23"]
    y-axis "stars" 24 --> 29
    line [25, 26, 27, 28, 28]
```

2026-11-24 25 → 2026-12-23 28（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `aa579a984eb2` · [字段定义](../../DATASET.md)*
