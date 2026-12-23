# lucas-maes/tinytrack

⭐ 9 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/lucas-maes/tinytrack) · [官网](https://lucasmaes.me/tinytrack) · 个人维护

**深度学习实验跟踪终端工具：统一查看与记录训练 runs**

tinytrack 是一个开源的深度学习实验跟踪 CLI，提供 Rust 编写的终端 TUI。它将多个来源的实验 runs 汇聚到同一终端工作区：支持读取 W&B、TensorBoard、SwanLab 及其自身的原生格式，并可通过 SSH 流式查看远程集群上的 runs（零远程安装、仅本地解密）。另提供 Python 绑定（pip 安装），可直接以加密、零数据库的 Rust 格式记录训练指标与 summary，支持上下文管理器与退出时自动 flush。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tt CLI 统一读取 W&B、TensorBoard、SwanLab 与原生格式的 runs
- SSH 流式查看远程集群 runs，零远程安装、本地解密
- Python 绑定以加密、零数据库格式直接记录训练日志
- 可绘制任意 CSV / TSV / JSONL 文件

## 适用场景

- 在终端集中查看分散在 W&B、TensorBoard 等工具中的训练实验
- 通过 SSH 在本地终端检查远程训练集群上的 runs
- 训练脚本中用 Python 绑定直接记录 loss 等指标

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L3:  fast open-source deep learning experiment tracker CLI
> L21: `tt` unifies runs across providers (W&B, TensorBoard, SwanLab, and native tinytrack) into one fast terminal workspa

## 星数曲线

```mermaid
xychart-beta
    title "lucas-maes/tinytrack 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-23"]
    y-axis "stars" 2 --> 10
    line [3, 4, 6, 8, 9, 9]
```

2026-12-10 3 → 2026-12-23 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `c30f891402c4` · [字段定义](../../DATASET.md)*
