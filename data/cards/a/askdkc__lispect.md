# askdkc/lispect

⭐ 3 · Common Lisp · MIT · 推送 2026-12-29 · [GitHub](https://github.com/askdkc/lispect) · 个人维护

**为 coding agent 定约束规则的静态类型 Lisp 编译器**

面向 coding agent 及其评审者的静态类型 Lisp：agent 修复 bug 时可同时提交不变量/契约（ensures、循环不变量、定理），编译器用 Z3 做符号执行与证明，验证通过的构建在后续编辑破坏规则时会被拒绝并给出反例输入。编译器、运行时与 bootstrap 均以 Lispect 自举，Apple silicon 上直接生成 ARM64（可用 NEON，可选 Metal/MLX GPU），另有 `--json reasoning` 模式配合 agent 的 `$lispect-reasoning` 协议、本地 ACL2/Lean 4 证明（默认无模型调用、无 API key）。主要面向 Apple silicon（macOS 13+）；证明不覆盖原生库调用与 GPU 行为。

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

- 契约+Z3 证明：回归破坏规则时验证构建失败并给出反例
- 自举编译器，Apple silicon 直接生成 ARM64（NEON 向量化）
- `--json reasoning` 与 `$lispect-reasoning` 协议供 agent 直接提交草稿并收到修订指令
- 可选 MLX 后端支持张量运算、SafeTensors 权重加载与 JPEG 处理

## 适用场景

- 把 agent 的修复经验沉淀为仓库内定理，CI 中强制每个 agent 遵守
- 让 agent 直接提交草稿并按返回的证明失败信息自我修订
- 在 Apple silicon 上编译 Common Lisp/Emacs Lisp 脚本子集为原生可执行文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Turn an AI coding mistake into a rule the next build enforces.**
> L7: Lispect is a statically typed Lisp for coding agents and their reviewers.
> L51: Ask the agent already in your chat to use `$lispect-reasoning`. It writes

## 星数曲线

```mermaid
xychart-beta
    title "askdkc/lispect 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `bfa27fd9717b` · [字段定义](../../DATASET.md)*
