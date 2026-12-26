# blaisewf/colab-gpu-allocator

⭐ 9 · Shell · MIT · 推送 2026-12-06 · [GitHub](https://github.com/blaisewf/colab-gpu-allocator) · 个人维护

**为 colab-cli 提供按优先级排队分配 Colab GPU 运行时的 Bash 脚本**

零依赖的 Bash 包装脚本，围绕 Google Colab CLI（colab-cli）实现 GPU 运行时的可靠分配：按用户指定的加速器优先级列表循环等待（如 H100→G4→A100），自动剔除因账户配额被拒绝的 GPU 类型，用锁文件防止重复会话，对 429/拒绝响应做指数退避。要求 Bash 4+ 且已安装并认证 colab-cli。可选 --probe 通过 nvidia-smi 验证内核就绪。MIT 许可。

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

- 按优先级列表循环分配 GPU，自动剔除账户无权使用的加速器
- 锁文件机制防止并发分配与重复运行时
- 429/Allocation refused 指数退避（120s→600s），503/超时保持快速重试
- --probe 选项用 nvidia-smi 验证内核可执行后才返回成功

## 适用场景

- 在脚本/CI 中等待并获取指定的 Colab GPU 运行时
- 避免多终端同时申请造成重复会话
- 按账户配额自动调整申请的 GPU 类型列表

## 场景标签

 · 领域:ML 基础设施/开发工具

## 证据(README 行号)

> L3: A lightweight, dependency-free Bash wrapper around `colab-cli` that reliably waits for and allocates a Google Colab 
> L7: - **Priority-ordered GPU fallback:** Cycles through a list of accelerators (e.g. `H100 G4 A100` or `A100 L4 T4`) unt

## 星数曲线

```mermaid
xychart-beta
    title "blaisewf/colab-gpu-allocator 星数(近 5 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 10
    line [4, 7, 8, 9, 9]
```

2026-12-07 4 → 2026-12-26 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e9c9b07911aa` · [字段定义](../../DATASET.md)*
