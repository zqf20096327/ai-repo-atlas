# dralgroup/mlatom

⭐ 177 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/dralgroup/mlatom) · [官网](http://mlatom.com) · 组织维护 · 中文 README

**科研人员的机器学习+量子化学原子模拟软件包**

MLatom 是开源的原子模拟软件包，结合机器学习与量子化学方法（DFT、波函数、半经验近似），可做几何优化、过渡态搜索、分子动力学、光谱模拟等。提供 Python 库、输入文件、命令行三种使用方式，支持本地 pip 安装或在线平台零安装运行。核心理念是 AI 增强量子力学方法（AIQM1/AIQM2/AIQM3、UAIQM），以半经验计算成本达到更高精度；依赖 PyTorch，官方仅在 Linux 上验证，Windows 不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 增强量子力学方法 AIQM1/AIQM2/AIQM3、UAIQM 为原生方法
- 支持训练与使用多种 ML 势（KREG、GAP-SOAP、ANI、MACE）及主动学习、Δ-learning、迁移学习
- 浏览器在线运行（Aitomistic Hub / Aitomistic Lab@XMU），无需安装
- 通过接口对接 PySCF、Gaussian、ORCA、xtb 等量子化学程序

## 适用场景

- 用 AIQM2 等方法以较低成本做分子几何优化与单点计算
- 训练机器学习势并做分子动力学或非绝热动力学模拟
- 计算 IR/Raman/UV-vis 光谱与热化学性质
- 用 Python/输入文件/命令行组合方法与任务构建模拟工作流

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: MLatom is an open-source package for **atomistic simulations with machine learning and quantum chemical methods** —
> L61: Optimize the geometry of a water molecule with **AIQM2** — an AI-enhanced quantum-mechanical method (native to MLat
> L89: - **Methods** — universal ML potentials (ANI, AIMNet2); AI-enhanced QM methods (UAIQM, AIQM1, AIQM2, AIQM3) approac

## 星数曲线

```mermaid
xychart-beta
    title "dralgroup/mlatom 星数(近 9 点)"
    x-axis ["2026-11-11", "2026-11-15", "2026-11-18", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-05", "2026-12-09", "2026-12-10"]
    y-axis "stars" 167 --> 178
    line [168, 169, 170, 171, 172, 173, 176, 177, 177]
```

2026-11-11 168 → 2026-12-10 177（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e3af36af0e7e` · [字段定义](../../DATASET.md)*
