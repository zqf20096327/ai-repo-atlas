# sgl-project/sgl-amd-mono

⭐ 32 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/sgl-project/sgl-amd-mono) · 组织维护

**SGLang 的 AMD GPU 单核插件：加速小批量解码与验证**

作为 SGLang 的通用插件，将其覆盖模型的小批量 decode 与 verify 步骤合并为持久化 kernel，单次或两次 launch 完成整个 decoder 层（attention、MoE、两次张量并行 all-reduce）。通过 `--enable-amd-monokernel` 启用，启动时检查环境、模型加载后构建 kernel；未被覆盖的步骤仍走 SGLang 原生代码。面向在 AMD Instinct MI350X/MI355X（gfx950）上运行 SGLang 的部署者，支持 DeepSeek、GLM、Qwen、Kimi、MiniMax 等模型，处于实验阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 小批量 decode/verify 合并为 1-2 次 launch 的持久化 kernel
- 通过 SGLang 启动开关启用，未覆盖步骤回退 SGLang 原生前向
- 支持多种模型与可选 kernel 实现（gluon/tlx）
- 不支持的配置会在启动时逐条列出原因

## 适用场景

- 在 MI350X/MI355X 上部署 SGLang 推理服务
- 对 DeepSeek/GLM/Qwen 等模型做小批量解码加速
- PD 分离部署中对 decode 节点启用单核加速

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: The package is an SGLang
> L10: general plugin.
> L11: Start SGLang with `--enable-amd-monokernel` and it checks the setup at startup,

## 星数曲线

```mermaid
xychart-beta
    title "sgl-project/sgl-amd-mono 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-28", "2027-01-02"]
    y-axis "stars" 25 --> 33
    line [26, 27, 28, 29, 30, 31, 32, 32]
```

2026-12-03 26 → 2027-01-02 32（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `db4ed6ccd0ce` · [字段定义](../../DATASET.md)*
