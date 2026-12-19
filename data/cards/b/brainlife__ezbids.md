# brainlife/ezbids

⭐ 32 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/brainlife/ezbids) · [官网](https://brainlife.io/ezbids) · 组织维护

**神经科学数据半自动转换为 BIDS 标准，含本地 AI 导入器**

ezBIDS 将神经生理（EEG/MEG/iEEG/NIRS/EMG）、神经影像（MRI/PET）与显微数据转换为 BIDS 标准结构，提供三种形态：brainlife.io 网页服务、Electron 桌面应用与 aimport Python CLI。流程为启发式规则生成 BIDS 首选结构，用户在浏览器中核验修改；aimport 含可选 AI agent（仅读取脱敏文本，无模型时由启发式规则工作）、去标识（去脸、日期偏移、剔除标识符）与 BIDS v1.11.2 校验。桌面端与 aimport 均为 beta，需从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 三种使用方式：网页服务、Electron 桌面应用、aimport CLI
- 本地数据不上传，AI 模型可选且仅见脱敏文本
- 支持 MRI/PET、OME-TIFF/CZI 等显微格式与 EEG/MEG 等多种记录格式
- 输出通过 BIDS validator 校验后方可上传

## 适用场景

- 将扫描仪或电生理记录数据半自动整理为 BIDS 数据集
- 在本地完成去标识化后再上传 OpenNeuro 等开放库
- 机构内部署避免原始数据出站

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: The secure, semi-automated mapping of neuroscience data (neurophysiology, neuroimaging and microscopy) to the Brain 
> L38: - **aimport** (`aimport/`, beta), a local importer that runs on your own computer with an optional AI agent and de-
> L69: aimport (`aimport/`, brainlife.io/aimport) is the local, agentic alternative, in **beta: run it from source today; 

## 星数曲线

```mermaid
xychart-beta
    title "brainlife/ezbids 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-19"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-26 32 → 2026-12-19 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6d914f894b2d` · [字段定义](../../DATASET.md)*
