# ainfosec/FISSURE

⭐ 2,097 · Python · GPL-3.0 · 推送 2026-12-18 · [GitHub](https://github.com/ainfosec/FISSURE) · [官网](https://twitter.com/FissureRF) · 组织维护

**面向 RF 与逆向工程的开源信号实验框架**

FISSURE 是开源的射频与网络实验、自动化与分布式操作框架，整合 SDR 硬件、信号处理、传感器节点、测向定位、协议分析与目标管理于统一环境。核心机制为插件/Action/Operation 的模块化架构，可本地或跨 IP 网络的分布式 Sensor Node 执行工作流，并通过共享信息模型（SOI、Target、Detection、Artifact 等）串联各工作流；支持 TAK 集成与 Apptainer 容器化部署。面向操作人员、研究者、教育者与学生。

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

- 分布式多传感器集成与辐射源测向定位
- 插件/Action/Operation 模块化架构，支持本地与远程执行
- 信号分析工作流：检测、捕获、特征提取、协议发现
- 与 ATAK/WinTAK/TAK Server 共享态势信息

## 适用场景

- 对未知射频信号做检测、捕获与协议逆向分析
- 部署分布式传感器节点进行辐射源定位与跟踪
- 搭建 SDR、DSP 与无线安全的教学实验环境

## 场景标签

 · 领域:射频/信号处理与安全研究

## 证据(README 行号)

> L47: FISSURE is an **open-source framework for RF and cyber experimentation, automation, and distributed operations**. I
> L84: - **Plugins:** Contain Actions, Operations, and supporting resources that package and deploy new hardware support, 
> L115: - Integrate custom analysis, external tools, and emerging AI/ML capabilities

## 星数曲线

```mermaid
xychart-beta
    title "ainfosec/FISSURE 星数(近 13 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-25", "2026-11-27", "2026-11-30", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 2079 --> 2097
    line [2082, 2081, 2080, 2081, 2082, 2084, 2093, 2092, 2093, 2095, 2094, 2096, 2096]
```

2026-11-20 2,082 → 2026-12-19 2,096（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7c26dfba39e5` · [字段定义](../../DATASET.md)*
