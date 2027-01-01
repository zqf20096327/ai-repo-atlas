# ainfosec/FISSURE

⭐ 2,103 · Python · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/ainfosec/FISSURE) · [官网](https://twitter.com/FissureRF) · 组织维护

**面向操作者与科研人员的开源 RF 信号分析与逆向工程框架**

FISSURE 是一个开源的射频（RF）与网络实验、自动化和分布式操作框架，将 SDR 硬件、信号处理、传感器节点、测向定位、协议分析与态势感知整合在同一可扩展环境中。支持单机工作站运行，也可跨 IP 网络分布式部署 Sensor Nodes；通过插件/Action/Operation 模块化架构扩展硬件、协议与分析工具，并可通过 TAK（ATAK/WinTAK/TAK Server）共享目标与检测结果。框架强调 AI/ML 能力接口属于路线图中的新兴方向，README 未给出具体的 AI 模型输出功能。安装方式在 README 后文提供（源码与二进制途径）。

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

- 检测、分类、捕获与分析 RF 信号；录制、检查、重放与处理 IQ 数据
- 分布式 Sensor Nodes 架构：多节点关联、测向定位与目标跟踪
- 插件/Action/Operation 模块化架构，无需修改核心即可扩展能力
- 通过 TAK/ATAK/WinTAK 共享目标、检测、告警与定位结果

## 适用场景

- 用 SDR 硬件搭建分布式射频信号监测与测向系统
- 教学 SDR、DSP、无线安全与协议逆向工程课程
- 对无线协议做模糊测试、漏洞分析与可复用测试工作流
- 将 RF 检测与目标信息接入 TAK 态势感知体系

## 场景标签

 · 领域:射频/信息安全

## 证据(README 行号)

> L47: FISSURE is an **open-source framework for RF and cyber experimentation, automation, and distributed operations**. I
> L75: - Integrate custom analysis, external tools, and emerging AI/ML capabilities
> L176: - **Automation, Provenance & AI/ML:** Strengthen traceable execution, structured context, workflow automation, and

## 星数曲线

```mermaid
xychart-beta
    title "ainfosec/FISSURE 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2080 --> 2105
    line [2082, 2084, 2093, 2092, 2093, 2095, 2094, 2096, 2097, 2098, 2099, 2100, 2101, 2103, 2103]
```

2026-12-02 2,082 → 2027-01-01 2,103（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `e8f7642dd9af` · [字段定义](../../DATASET.md)*
