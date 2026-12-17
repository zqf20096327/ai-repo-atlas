# ghadinehme/CADFit

⭐ 112 · Python · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/ghadinehme/CADFit) · [官网](https://ghadinehme.github.io/cadfit.github.io/) · 组织维护

**从网格重建可编辑 CAD 程序的优化框架（科研代码）**

ICML 2026 论文的官方代码库：CADFit 将网格到 CAD 的重建表述为对可执行 CAD 程序的 IoU 优化，通过增量拟合与几何反馈验证参数化操作（拉伸、旋转、倒角、布尔并/差）恢复可编辑的构造序列；候选程序经 CadQuery 构建验证，输出可执行的 Python 脚本与最终 STL。支持 STL、点云、图像转 3D（配合 Hunyuan3D）等多种网格来源。安装需 conda 环境加 pip 依赖，提供命令行与 Python 调用方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 安装:github 包 `release-assets` 月下载无数据

## 能力要点

- IoU 驱动的优化，候选程序经 CadQuery 内核验证
- 操作集含 Extrude/Revolve/Fillet/Chamfer 与布尔 Union/Cut
- 模态无关：STL、点云、图像转 3D（Hunyuan3D）网格均可处理
- 输出可复现实体的 CadQuery Python 程序

## 适用场景

- 将 STL 网格批量重建为可编辑 CAD 程序
- 配合图像转 3D 模型搭建图像到 CAD 端到端流程
- 为下游学习模型生成紧凑的构造序列监督数据

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: **CADFit** is a hybrid optimization-based framework that recovers complex, editable CAD construction sequences from
> L36: conda create -n cadfit-env python=3.10 && conda activate cadfit-env
> L103: ## License

## 星数曲线

```mermaid
xychart-beta
    title "ghadinehme/CADFit 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 96 --> 113
    line [97, 100, 101, 102, 103, 104, 105, 106, 107, 108, 109, 110, 111, 112, 112]
```

2026-11-18 97 → 2026-12-17 112（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `12f52fa8c7ad` · [字段定义](../../DATASET.md)*
