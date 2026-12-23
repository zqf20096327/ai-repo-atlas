# meakbiyik/torchcache

⭐ 47 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/meakbiyik/torchcache) · [官网](https://torchcache.readthedocs.io) · 个人维护

**为 PyTorch 开发者缓存模型输出的装饰器库**

一个 Python 库，通过装饰器语法对 PyTorch 模块或纯 Python 函数的输出做即时缓存，支持内存与磁盘持久化两种方式，缓存文件可选 Zstandard 压缩并跨版本保持格式一致。采用 MRU（最近使用优先淘汰）策略管理内存/磁盘占用，面向训练场景。缓存输出不传递梯度。要求 Python 3.9+ 与 PyTorch 2.0+，模块需为 nn.Module 子类且 forward 返回单个 (B,*) 形状张量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 装饰器接口，一行代码缓存 nn.Module 或任意函数输出
- 内存/磁盘两种缓存方式，支持 Zstandard 压缩持久化
- MRU 淘汰策略适配训练场景的内存/磁盘管理

## 适用场景

- 缓存计算开销大的预训练模型（如视觉 Transformer）的输出以加速训练/推理流程
- 对重复调用的纯 Python 函数结果做持久化缓存
- 训练循环中控制缓存占用的内存与磁盘

## 场景标签

 · 领域:机器学习基础设施/缓存工具

## 证据(README 行号)

> L6: Effortlessly cache PyTorch module outputs or PyTorch-heavy functions on-the-fly with `torchcache`.
> L14: - Cache PyTorch module outputs or pure Python functions either in-memory or persistently to disk.
> L21: pip install torchcache

## 星数曲线

```mermaid
xychart-beta
    title "meakbiyik/torchcache 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 46 --> 48
    line [47, 47]
```

2026-12-21 47 → 2026-12-23 47（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `824b84c0dfaa` · [字段定义](../../DATASET.md)*
