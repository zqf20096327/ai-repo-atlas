# sgl-project/sgl-amd-mono

⭐ 32 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/sgl-project/sgl-amd-mono) · 组织维护

**SGLang 的 AMD GPU 单内核解码插件，加速小批量推理**

为 SGLang 推理框架提供的 AMD monokernel 插件包：将所覆盖模型的小批量 decode 与 verify 步骤编译为持久内核，把注意力、MoE 块与张量并行 all-reduce 合并到一两次 launch 中执行，其余步骤仍走 SGLang 原代码。通过 `--enable-amd-monokernel` 启动并支持按实现切换；目前为实验状态，支持模型与配置可能变动。需 SGLang ROCm 镜像环境，DeepSeek-V4.1-Flash 步骤还需 hipcc 与 ninja。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 覆盖 DeepSeek/GLM/Qwen/Kimi 等 11 组模型的 decode 与目标验证步骤
- 单内核将注意力、MoE 与张量并行 all-reduce 合并为一至两次 launch
- 作为 SGLang 通用插件，加 flag 启用、去 flag 后 SGLang 不受影响
- 不支持的配置会在启动时中止并列出原因

## 适用场景

- 在 AMD MI350X/MI355X 上部署 SGLang 服务并加速小批量 decode
- 为已支持的模型启用持久内核化的 verify/draft 流程
- 按模型选择不同的内核实现（默认/gluon/tlx）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: The package is an SGLang
> L10: general plugin.
> L11: Start SGLang with `--enable-amd-monokernel` and it checks the setup at startup,

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sgl-amd-mono 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31"]
    y-axis "stars" 20 --> 33
    line [21, 25, 26, 27, 28, 29, 30, 31, 32, 32]
```

2026-12-01 21 → 2026-12-31 32（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `37e27ef599c4` · [字段定义](../../DATASET.md)*
