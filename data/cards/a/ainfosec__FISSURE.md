# ainfosec/FISSURE

⭐ 2,098 · Python · GPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/ainfosec/FISSURE) · [官网](https://twitter.com/FissureRF) · 组织维护

**给射频与逆向工程人员的开源 SDR 实验框架**

FISSURE 是面向射频与网络实验、自动化和分布式作业的开源框架，将 SDR 硬件、信号处理、传感器节点、定位、协议分析与态势感知整合在单一可扩展环境中。可单机运行，也可经 IP 网络扩展为分布式传感器节点；以插件、Action、Operation 模块化结构承载新硬件、协议与分析能力，并经 TAK 分享目标与检测结果。README 可见部分未给出具体安装步骤，另提及 Apptainer 容器化部署；AI/ML 为计划接入的扩展方向。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RF 信号检测、分类、捕获，IQ 数据录制、回放与操作
- 分布式传感器节点、多节点定位与 TAK（ATAK/WinTAK）集成
- 插件/Action/Operation 模块化扩展与多步工作流自动化
- 支持独立工作站、分布式节点、无头 Hub 与 Apptainer 容器部署

## 适用场景

- 对无线信号做侦测、捕获、回放与协议逆向
- 用分布式 SDR 节点做辐射源定位与目标跟踪
- 教学 SDR、DSP 与无线安全课程
- 接入自有 AI/ML 分析流程扩展信号分类能力

## 场景标签

 · 领域:无线安全/射频实验框架

## 证据(README 行号)

> L47: FISSURE is an **open-source framework for RF and cyber experimentation, automation, and distributed operations**. I
> L60: - **Researchers:** Develop and evaluate new RF, cyber, automation, AI/ML, and signal-processing techniques.
> L175: - **Geolocation, Targets & TAK:** Continue improving multi-node geolocation, target awareness, operator workflows,

## 星数曲线

```mermaid
xychart-beta
    title "ainfosec/FISSURE 星数(近 14 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 2079 --> 2099
    line [2081, 2080, 2081, 2082, 2084, 2093, 2092, 2093, 2095, 2094, 2096, 2097, 2098, 2098]
```

2026-11-24 2,081 → 2026-12-23 2,098（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a9814fa863a2` · [字段定义](../../DATASET.md)*
