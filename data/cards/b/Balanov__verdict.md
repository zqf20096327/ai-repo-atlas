# Balanov/verdict

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/Balanov/verdict) · 个人维护

**为 AI agent 工具调用做本地语义结果校验的分类器**

面向 coding agent、CI runner 与工具调用系统的研究预览项目：读取命令、exit code、stdout、stderr 等证据，将 CLI 调用结果分类为 success/failure/blocked/unknown 四类，突破仅凭 exit code 0 判成功的局限。模型为 197 KB 的 int8 字符 n-gram 多分类逻辑回归，纯 Python 标准库推理，零运行时依赖、无网络调用，CPU 本地运行，输出可解释标签而非分数。官方声明其为 advisory 分类器，需保留确定性检查作为权威依据；语料为合成且偏英文。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 197 KB int8 本地模型，纯标准库推理，无网络与遥测
- 四类输出契约：success/failure/blocked/unknown，附原因说明
- held-out 基准 192 例（48 个未见 CLI 家族）准确率 93.2%
- 提供 Python API、CLI 命令与浏览器内运行的 demo

## 适用场景

- 在 CI 中检测 pytest 零收集但 exit 0 的假成功
- 让 agent 在重试或宣告完成前区分失败与环境阻塞
- 本地校验 CLI 工具调用的真实执行结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2:  A 197 KB local semantic outcome classifier for CLI tool calls.
> L22: - A local semantic classifier for CLI tool calls - 197 KB, no model, no network.
> L32: Verdict is a research preview of a semantic outcome layer for coding agents, CI runners, and tool-using systems. It

## 星数曲线

```mermaid
xychart-beta
    title "Balanov/verdict 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-03", "2026-12-12", "2026-12-27"]
    y-axis "stars" 38 --> 42
    line [41, 40, 39, 40, 40]
```

2026-11-28 41 → 2026-12-27 40（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fc002ba36ff5` · [字段定义](../../DATASET.md)*
