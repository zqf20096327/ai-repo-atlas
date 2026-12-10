# lomolabs/lomina

⭐ 6 · C++ · MIT · 推送 2026-12-08 · [GitHub](https://github.com/lomolabs/lomina) · [官网](https://perf.lomo.dev/) · 组织维护

**面向双路工作站/服务器的 Strata 推理引擎调优分支，服务 MoE LLM**

Lomina 是 lomo.dev 对 Lamina（Strata 推理引擎的分支）的再分支，包含 67 个引擎补丁与 Linux 性能调优，面向带双 CPU 插槽、NUMA 节点、大内存与专用 NVIDIA GPU 的工作站/服务器负载。README 记录在 ThinkStation P920 上以两条或四条全上下文流运行 Qwen3.8-Flash-Next（125B MoE），并与 llama.cpp 在相同权重上做解码速度、能耗与输出一致性对比；所有速度/内存改动通过默认关闭的环境开关控制，附 docs/PATCHES.md 补丁清单、测试报告与 tests/ 下 22 个测试文件。桌面 PC 场景 README 明确建议改用上游。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 67 个引擎补丁逐条列于 docs/PATCHES.md，每补丁一个 commit
- 双流/四流批量槽位、双 GPU lane 与两级 K/V（VRAM+锁页内存）
- 温度 0 输出字节级一致（exact）作为核心设计约束，配套 kq_parity 等校验工具
- Linux 层调优：核绑定、NUMA 本地内存、巨页、GPU 中断隔离与功耗上限

## 适用场景

- 在双路工作站上以 2-4 条并发流服务大参数 MoE 模型
- 需要对推理输出做字节级复现/一致性验证的部署
- 参考其补丁与系统调优方法优化自有推理引擎

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Built on the Strata inference engine, tuned for workstation and server loads: exact, full-context LLM
> L17: Strata, by Niko1221 and the Strata contributors, is the engine all of this stands on.
> L19: fork of Lamina, tuned for workstation and server loads. It serves

## 星数曲线

```mermaid
xychart-beta
    title "lomolabs/lomina 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-07", "2026-12-10"]
    y-axis "stars" 4 --> 7
    line [5, 6, 6]
```

2026-12-05 5 → 2026-12-10 6（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `62cc5800b947` · [字段定义](../../DATASET.md)*
