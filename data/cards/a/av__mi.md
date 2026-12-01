# av/mi

⭐ 107 · JavaScript · 推送 2026-11-11 · [GitHub](https://github.com/av/mi) · 个人维护

**给开发者的极简沙箱化 agentic coding 工具：循环+两工具+LLM**

以约 30 行核心循环实现的 agentic coding harness：LLM 循环调用、工具执行、结果回填。默认提供 bash（完整系统访问）与 skill（markdown 工作簿）两个工具，另带 delegate/goal 实现子代理委派与评审循环。支持自扩展工具（.mjs 热加载）、Docker 沙箱模式、REPL 与非交互/管道模式。接入任意 OpenAI 兼容 API，配置经环境变量或 ~/.mi/config.json，通过 npm 包运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- bash 工具提供完整系统访问，支持 timeout 与后台任务
- delegate/goal 工具实现子代理与 judge 评审循环（默认上限 128 次迭代）
- self-extending：代理可通过 self skill 编写自己的工具
- --sandbox 模式在 Docker 容器内运行，挂载当前目录

## 适用场景

- 用最小实现理解 agentic loop 的内部机制
- 在沙箱中让代理执行重构、修测试等编码任务
- 通过管道/脚本在 CI 中非交互式调用代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: agentic coding in 30 loc. a loop, two tools, and an llm.
> L16: - `--sandbox` mode: run inside a Docker container with PWD mounted — safe for destructive experiments. the containe

## 星数曲线

```mermaid
xychart-beta
    title "av/mi 星数(近 8 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-26", "2026-12-01"]
    y-axis "stars" 101 --> 108
    line [102, 103, 104, 102, 105, 106, 107, 107]
```

2026-10-29 102 → 2026-12-01 107（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `79b1fddcf919` · [字段定义](../../DATASET.md)*
