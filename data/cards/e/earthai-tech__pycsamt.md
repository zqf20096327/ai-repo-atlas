# earthai-tech/pycsamt

⭐ 47 · Python · LGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/earthai-tech/pycsamt) · [官网](https://pycsamt.org) · 个人维护

**电磁地球物理科研工具库：处理、反演、AI 辅助解释一体化**

面向可控源与天然源电磁地球物理（CSAMT、AMT、MT、TDEM）的全流程 Python 工具包，采用类 scikit-learn API：从野外原始文件经质量控制、校正、正演、反演到出图。核心机制包括 25 种处理校正方法目录、Occam2D/ModEM/MARE2DEM 经典反演器、物理信息（PINN）与混合深度学习反演器、IoT 野外遥测接入，以及由 Anthropic/OpenAI/Gemini 驱动的 LLM agent。提供 Python API、CLI、Web 仪表盘与桌面 GUI 四种接口；桌面版为试用+许可模式，核心库为 LGPL-3.0。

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

- EDJ/Zonge/J/MARE2DEM/EMTF-XML 等多格式数据读写与质控
- 经典反演器（Occam2D/ModEM/MARE2DEM）+ PINN 与混合深度学习反演
- 自然语言驱动的 AI agent 与可复现 YAML/JSON 管线
- Python API、CLI、Web 仪表盘、桌面 GUI 四种接口共用同一引擎

## 适用场景

- 处理与反演野外电磁勘测数据并生成出版级图件
- 用 PINN/深度学习做去噪、补缺、异常检测与不确定性估计
- 通过自然语言让 agent 代跑地球物理处理流程
- 接入 IoT 野外遥测做边缘质控与采集监控

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L56: - 🧠 **AI-assisted processing & inversion** — learned denoising, gap-filling,
> L65:  LLM-driven agents (Anthropic, OpenAI, Gemini), a web dashboard, and a

## 星数曲线

```mermaid
xychart-beta
    title "earthai-tech/pycsamt 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-27", "2026-12-07"]
    y-axis "stars" 42 --> 48
    line [43, 45, 46, 47, 47]
```

2026-11-07 43 → 2026-12-07 47（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `a1426bc94651` · [字段定义](../../DATASET.md)*
