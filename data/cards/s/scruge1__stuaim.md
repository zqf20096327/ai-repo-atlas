# scruge1/stuaim

⭐ 24 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/scruge1/stuaim) · 个人维护

**本地低显存模型的 agent 运行框架：持久项目与独立验证**

面向低显存本地模型的命令行 agent harness 与项目控制器，通过管理 Pi 助手连接已有的本地 OpenAI 兼容模型端点，提供持久项目、绑定来源的记忆检索、受限上下文与安全恢复。核心机制是独立控制器在记录任务状态前校验输出，本地验证结果上限为 tested、不可自升为 blessed。完整引导脚本目前针对 Linux x86_64 + glibc；Windows/macOS 直装路径能力不同。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 独立控制器在记录状态前校验任务输出（tested/blessed 信任边界）
- 绑定来源的记忆检索与确定性 Dream 候选审查
- 接入已有本地 OpenAI 兼容模型端点，模型下载与默认安装分离
- 离线 SSOT/verifier 门禁与模型无关的任务契约

## 适用场景

- 在低显存本地硬件上运行带验证的 agent 项目
- 需要记忆有来源、状态经过校验的长周期任务
- 以只读方式盘点本机模型文件与 NVIDIA GPU 资源

## 场景标签

`Agent 记忆` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: This repository contains the public command-line harness and project controller behind the STUAIM work. The managed 
> L67: **Pi runs the conversation and tools; the project-owned controller decides what the evidence establishes.** An inde

## 星数曲线

```mermaid
xychart-beta
    title "scruge1/stuaim 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-03", "2026-12-10", "2026-12-21"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-11-22 21 → 2026-12-21 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1a4df8772a48` · [字段定义](../../DATASET.md)*
