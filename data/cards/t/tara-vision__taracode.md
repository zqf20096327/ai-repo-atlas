# tara-vision/taracode

⭐ 51 · Go · MIT · 推送 2026-12-18 · [GitHub](https://github.com/tara-vision/taracode) · [官网](https://code.tara.vision) · 组织维护

**本地运行的 DevOps/云运维 AI 助手 CLI，全程数据不出机**

以 Go 编写的命令行 DevOps 与云 SRE 助手，通过本地引擎 taraengine 运行模型，提供 Kubernetes、Terraform、Docker 与多云部署的问答与操作。默认 investigate 只读模式，operate 模式下变更经过受保护目标、deny 模式与强制 dry run 的策略门控；工具调用按参数分类读写，输出脱敏并记录审计日志。自带公开 scoreboard，在 RTX 5090 与 M4 Max 两台机器上评测九个本地模型的 DevOps 任务通过率。安装依赖 brew/curl 脚本或 go install。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认只读 investigate 模式，operate 模式带策略门控与必需 dry run
- 15 个按参数分类读/写的工具，输出脱敏并留存变更审计日志
- 公开 scoreboard：九个本地模型在两台机器上的 DevOps 任务通过率评测
- 通过 OpenAI-compatible 接口可指向 vLLM、llama.cpp 等其他服务器

## 适用场景

- 本地排查 Kubernetes 集群与基础设施问题
- 以策略管控的 operate 模式执行 Terraform/kubectl 变更
- 离线环境下为 SRE 工作流选择合适的本地模型

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3:  DevOps & Cloud SI Assistant
> L35: - **Privacy-first** - Runs fully local on taraengine, your data never leaves your machine

## 星数曲线

```mermaid
xychart-beta
    title "tara-vision/taracode 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 50 --> 52
    line [51, 51]
```

2026-11-22 51 → 2026-12-21 51（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `980210b3eec0` · [字段定义](../../DATASET.md)*
