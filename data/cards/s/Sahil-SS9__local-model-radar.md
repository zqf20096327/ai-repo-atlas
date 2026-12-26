# Sahil-SS9/local-model-radar

⭐ 4 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Sahil-SS9/local-model-radar) · 个人维护

**每日评估本地 AI 模型并筛出值得尝试者的只读雷达工具**

在用户自己的机器上运行的每日只读巡检工具：从 Hugging Face、GitHub、多个基准榜单等公开来源收集新发布的本地模型，按用户的硬件（NVIDIA 显卡、Mac、CPU 及内存/格式/质量损失）判断可运行性，与用户现有模型在同组测试上比较，输出带置信度的建议，默认每天最多 2 条新建议、每周 5 条。默认只读取不下裁不运行模型；可作为 Hermes 插件安装，也可独立以 Python 3（仅标准库）运行，并可选启动 MCP server 供 Claude Code/Codex 等读取页面数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按用户登记的机器硬件（内存、格式、显卡/Mac/CPU）判断新模型可运行性
- 与用户现有模型在同组测试上对比，仅胜出才算更好
- 三级置信度（confirmed / worth testing / claim）并说明保留原因
- 默认 reporting-only：不下载、不运行模型；可选 MCP server 无网络无写入

## 适用场景

- 每周有大量新本地模型发布时，筛选适合自己硬件的少数候选
- 判断新模型是否真的比当前在用的模型更好
- 通过 MCP 让 Claude Code/Codex 读取每日模型评估结果

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L14: Hundreds of local models appear every week. Most will not fit your hardware, and most that fit are no better than w
> L25: How Model Radar works: public sources feed a daily run on your computer, which collects, checks fit, judges and sug

## 星数曲线

```mermaid
xychart-beta
    title "Sahil-SS9/local-model-radar 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `51e609dc8e79` · [字段定义](../../DATASET.md)*
