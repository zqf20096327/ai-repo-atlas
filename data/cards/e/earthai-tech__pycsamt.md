# earthai-tech/pycsamt

⭐ 47 · Python · LGPL-3.0 · 推送 2026-11-27 · [GitHub](https://github.com/earthai-tech/pycsamt) · [官网](https://pycsamt.org) · 组织维护 · 中文 README

**电磁地球物理科研工具箱：数据处理、反演与 AI 辅助**

pyCSAMT v2 是覆盖受控源与天然源电磁地球物理（CSAMT/AMT/MT/TDEM）全流程的 Python 工具箱：从 EDI、Zonge 等野外文件读取，经质量控制、校正、正演模拟，到 Occam2D/ModEM/MARE2DEM 反演与成果成图。AI 部分包括学习型去噪、补缺、异常检测，PINN 与混合深度学习反演器，以及由 Anthropic/OpenAI/Gemini 驱动的 LLM Agent。提供 Python API、CLI、Web 仪表盘与桌面 GUI 四种接口；需 Python 3.10+，ML 后端与 agent SDK 为可选安装项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 CSAMT/AMT/MT/TDEM 数据 I/O、QC、校正、正演、反演全流程
- 25 种处理方法目录与 Occam2D/ModEM/MARE2DEM 经典反演
- PINN 与混合深度学习反演器（torch/tensorflow 可选后端）
- Python API、CLI、Web 仪表盘、桌面 GUI 四种接口

## 适用场景

- 处理与反演野外电磁勘探数据并出出版级断面图
- 用 PINN 从站点数据做物理约束反演
- 用自然语言让 AI Agent 代跑处理与反演流程
- 野外 IoT 遥测采集与边缘质控接入处理管线

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L54: - 🧠 **AI-assisted processing & inversion** — learned denoising, gap-filling,
> L63:  LLM-driven agents (Anthropic, OpenAI, Gemini), a web dashboard, and a
> L148: inv = PINN2D(n_layers=64, epochs=3000, backend="torch")

## 星数曲线

```mermaid
xychart-beta
    title "earthai-tech/pycsamt 星数(近 7 点)"
    x-axis ["2026-10-29", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-27", "2026-12-01"]
    y-axis "stars" 42 --> 48
    line [43, 45, 43, 45, 46, 47, 47]
```

2026-10-29 43 → 2026-12-01 47（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `3d4580fbdd3d` · [字段定义](../../DATASET.md)*
