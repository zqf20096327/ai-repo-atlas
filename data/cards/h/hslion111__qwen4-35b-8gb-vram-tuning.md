# hslion111/qwen4-35b-8gb-vram-tuning

⭐ 6 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/hslion111/qwen4-35b-8gb-vram-tuning) · 个人维护 · 中文 README

**8GB 显存笔记本跑 Qwen4-35B 的调参教程与基准报告**

一份记录在 RTX 4060 Laptop (8GB) + Ryzen 9 7945HX 平台上运行 Qwen4-35B-A3B (UD-IQ4_XS) 异构推理的调参文档：给出 32K/128K/256K 三档参数配置、五阶段演进路径、复现脚本与避坑清单，附 2K–250K 上下文压测、111 万 tokens 连续代码审计及 4×4 多场景评测的原始 CSV 数据与图表。依赖 Strata 引擎与 unsloth GGUF 权重，报告以 PDF 与 zip 形式发布于 GitHub Releases。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 32K/128K/256K 三档落地参数配置与启动脚本模板
- MTP 权重 Q4_0 重打包以降低显存占用
- 2K–250K 上下文分位压测与 4×4 多场景评测原始数据
- 显存预算与 CPU 线程数的跨平台换算公式

## 适用场景

- 在 8GB 显存笔记本上复现 128K 长上下文本地推理
- 参考专家缓存与线程数公式适配其他硬件平台
- 查阅长上下文吞吐基准原始数据

## 场景标签

`模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L13: 五阶段演进路径
> L65: - 强制 `cache_n = 0` 下，128K 主力档在 `4K → 16K → 64K → 126K` Decode 稳在 `90.7 → 95.1 → 97.9 → 83.5 tok/s`；256K 档在 `250.6K`

## 星数曲线

```mermaid
xychart-beta
    title "hslion111/qwen4-35b-8gb-vram-tuning 星数(近 3 点)"
    x-axis ["2026-12-10", "2026-12-20", "2026-12-21"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-10 5 → 2026-12-21 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `f790572def1b` · [字段定义](../../DATASET.md)*
