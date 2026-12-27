# aovestdipaperino/laya-rust

⭐ 18 · Rust · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/aovestdipaperino/laya-rust) · 个人维护

**Laya 非自回归类型化决策模型的纯 Rust 推理库**

在 candle 上实现 Laya 非自回归模型的推理：输入一个状态（文本或 JSON）与一组类型化问题，单次前向传播返回带校准概率的类型化答案，不生成文本。提供三种形态——CLI、绑 loopback 的本地 Web 控制台（含 prompt 检查器与预设）、Rust 库（同状态问题合批）。限制：权重约 847MB，base 检查点在官方 typed-decisions 基准上接近多数类基线，官方建议用微调变体；温度参数需在自己的数据上重校准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单次前向传播完成整组类型化问题（choice/score/noul 三类）
- CPU/Metal/CUDA 三后端，f16 加速可将权重驻留降至 0.84GB
- 本地 Web 控制台含 prompt 检查器、截断/裁剪提示与支持分诊等预设
- 输出 act 概率与熵导出的 confidence 字段

## 适用场景

- 对命令或文本状态做带概率的类型化判定（如外发数据分诊）
- 作为快速基底模型在其上做专门化微调
- 本地调试类型化决策问题的提问写法与预算配置

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Rust inference for Laya, a non-autoregressive
> L12: Pure Rust on candle — no Python, no torch, no ONNX

## 星数曲线

```mermaid
xychart-beta
    title "aovestdipaperino/laya-rust 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-28 18 → 2026-12-27 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `9ee5b761217b` · [字段定义](../../DATASET.md)*
