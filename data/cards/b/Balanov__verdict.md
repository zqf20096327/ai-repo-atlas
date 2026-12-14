# Balanov/verdict

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Balanov/verdict) · 个人维护

**给 AI agent 的 CLI 工具调用结果做本地语义核验的分类器**

一个 197 KB 的本地语义结果分类器，读取命令、exit code、stdout 与 stderr，将 CLI 工具调用结果判定为 success/failure/blocked/unknown 四类，解决「exit code 0 不等于真正成功」的问题（如 pytest 收集 0 个测试仍返回 0）。基于字符 n-gram + 逻辑回归，int8 权重，纯 Python 标准库运行，无网络、无第三方依赖，可在 CI 与本地使用。作者声明其为研究预览版，属建议性分类器，需保留确定性检查作为最终依据；语料为合成数据且偏英文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取命令、stdout、stderr 与 exit code 输出四分类结果，并给出可解释理由
- 197 KB int8 权重，纯 Python 标准库，无网络调用与遥测
- 提供 Python API 与 CLI 两种使用方式，含可复现的基准测试脚本
- 浏览器端演示运行同一量化权重，日志不上传

## 适用场景

- 在 CI 中核验测试命令是否真正执行了测试
- 让 coding agent 在重试或宣告完成前区分失败与环境阻塞
- 本地评估 agent 工具调用的实际产出证据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L22: - A local semantic classifier for CLI tool calls - 197 KB, no model, no network.
> L32: Verdict is a research preview of a semantic outcome layer for coding agents, CI runners, and tool-using systems. It
> L38: A process can exit successfully while running zero tests, returning an HTTP 500, waiting for a worker, or producing

## 星数曲线

```mermaid
xychart-beta
    title "Balanov/verdict 星数(近 9 点)"
    x-axis ["2026-11-15", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-30", "2026-12-03", "2026-12-12", "2026-12-14"]
    y-axis "stars" 34 --> 100
    line [94, 95, 43, 40, 41, 40, 39, 40, 40]
```

2026-11-15 94 → 2026-12-14 40（-54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `93bf5b284e49` · [字段定义](../../DATASET.md)*
