# lifeidle/qwen4-35b-a3b-5090-laptop-24gb

⭐ 14 · 推送 2026-12-14 · [GitHub](https://github.com/lifeidle/qwen4-35b-a3b-5090-laptop-24gb) · 个人维护 · 中文 README

**RTX 5090 笔记本 24GB 上 Qwen4-35B 本地推理实测数据集**

本地部署与多引擎基准测试仓库：在 RTX 5090 Laptop 24GB 上对 Qwen4-35B-A3B 做 72 组配置矩阵（并发 1–8 × spec 0–8，每组 5 轮）实测，覆盖 llama.cpp / Strata / Basalt / Magnitude 四引擎，记录聚合解码速度、TTFT、显存占用与 1M 上下文测试结果。提供中英双语文档页、原始 JSON/CSV 数据与基准方法说明。面向想在该硬件上本地运行该模型的用户，作为选型参考数据集，不含模型训练或应用代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 72 组并发×spec 配置矩阵，每组 5 轮实测
- 四引擎横评：llama.cpp / Strata / Basalt / Magnitude
- 长上下文实测通过 1,048,446 tokens 并记录 TTFT 与 decode 速度
- 中英双语文档与原始 JSON/CSV 数据公开

## 适用场景

- 查找 24GB 显存笔记本上运行 Qwen4-35B 的实测速度参考
- 对比不同推理引擎与量化格式在该硬件上的表现
- 获取可复现的基准原始数据

## 场景标签

`模型评测` `推理引擎` `模型量化` · 领域:评测与运维

## 证据(README 行号)

> L5: 本地部署与多引擎实测仓库。当前最快结果来自 **Basalt 0.7.2 + NVFP4 + DFlash2 spec 6 + 8 并发**。
> L30: - 四引擎横评：llama.cpp / Strata / Basalt / Magnitude

## 星数曲线

```mermaid
xychart-beta
    title "lifeidle/qwen4-35b-a3b-5090-laptop-24gb 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-10", "2026-12-18", "2026-12-19"]
    y-axis "stars" 10 --> 15
    line [11, 13, 14, 14]
```

2026-12-07 11 → 2026-12-19 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `fe2ff483a695` · [字段定义](../../DATASET.md)*
