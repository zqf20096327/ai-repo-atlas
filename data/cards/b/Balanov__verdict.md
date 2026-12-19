# Balanov/verdict

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/Balanov/verdict) · 个人维护

**为 AI agent 的 CLI 工具调用提供本地语义结果分类，补充退出码判断**

Verdict 是一个 197 KB 的本地语义结果分类器，用于判定 CLI 工具调用的实际结果。它读取命令、stdout、stderr 与退出码，输出 success/failure/blocked/unknown 四类标签及原因说明，弥补进程退出码 0 不代表任务完成的场景。模型为哈希字符 n-gram 加多类逻辑回归的 int8 量化线性模型，纯 Python 标准库运行于 CPU，无网络调用、无第三方依赖。README 声明其为研究预览版本，基准语料为合成数据且偏英文，属咨询性分类器，不能替代确定性校验。提供 Python API、CLI 与浏览器演示。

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

- 197 KB int8 线性模型，纯 Python 标准库本地 CPU 推理，无网络与遥测
- 输出 success/failure/blocked/unknown 四标签并给出可解释原因
- 合成数据基准：held-out 上准确率 93.2%，中位推理 0.54 ms（自报数据）
- 提供 pip 包、源码安装、CLI 与浏览器演示，含训练复现脚本

## 适用场景

- 在 coding agent 重试或上报完成前判定命令的真实执行结果
- CI 流水线中识别收集到 0 个测试却退出码为 0 的假成功
- 作为工具调用结果审计与评估流水线的一层咨询性分类

## 场景标签

`编码 Agent` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L2:  A 197 KB local semantic outcome classifier for CLI tool calls.
> L22: - A local semantic classifier for CLI tool calls - 197 KB, no model, no network.
> L32: Verdict is a research preview of a semantic outcome layer for coding agents, CI runners, and tool-using systems. It

## 星数曲线

```mermaid
xychart-beta
    title "Balanov/verdict 星数(近 7 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-30", "2026-12-03", "2026-12-12", "2026-12-19"]
    y-axis "stars" 38 --> 44
    line [43, 40, 41, 40, 39, 40, 40]
```

2026-11-20 43 → 2026-12-19 40（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d56620220b7f` · [字段定义](../../DATASET.md)*
