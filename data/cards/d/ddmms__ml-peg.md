# ddmms/ml-peg

⭐ 73 · Python · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/ddmms/ml-peg) · [官网](https://ddmms.github.io/ml-peg/) · 组织维护

**机器学习原子间势（MLIP）性能与外推能力的基准测试套件**

ML-PEG 提供 MLIP 基准测试工具链：通过 `ml_peg` CLI 运行 calc（计算）、analyse（分析）、app（Web 应用）等子命令，可对指定测试（如 X23）与指定模型（如 mace-mp-0a、orb-v3-consv-inf-omat）执行计算与分析；支持 Jupyter Notebook 教程指导新增基准与模型，提供 PyPI 安装、GitHub 源码安装与 Docker/Podman 镜像（仅 linux/amd64），维护一个在线参考部署站点。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ml_peg CLI 覆盖计算、分析、Web 应用、数据下载与清单查询
- 按测试与模型组合运行基准，如 ml_peg calc --test X23 --models ...
- 支持 PyPI、源码与 Docker/Podman（含 compose）多种部署方式
- 提供添加新基准的 Jupyter Notebook 教程

## 适用场景

- 评估不同 MLIP 在外推测试上的表现并对比结果
- 搭建本地 Web 应用浏览基准数据
- 为套件贡献新基准或新模型

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L63: To help run calculations, analysis, and the application, we provide the `ml_peg`
> L78: ml_peg calc --test X23 --models mace-mp-0a,orb-v3-consv-inf-omat
> L98: `ml_peg analyse` and `ml_peg app`, and the MLIPs that these can be run for.

## 星数曲线

```mermaid
xychart-beta
    title "ddmms/ml-peg 星数(近 4 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-27", "2026-12-06"]
    y-axis "stars" 70 --> 74
    line [71, 72, 73, 73]
```

2026-11-06 71 → 2026-12-06 73（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `dc05342eeedf` · [字段定义](../../DATASET.md)*
