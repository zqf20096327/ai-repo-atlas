# MassLab-SII/WorldAAKit

⭐ 278 · Python · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/MassLab-SII/WorldAAKit) · [官网](https://worldaa.sii.sh.cn/) · 组织维护

**面向研究者的世界模型统一评测工具包（四类任务/八维能力）**

实现 WorldAA 框架的开源评测工具包，覆盖视觉理解、媒体生成、交互式世界响应、机器人闭环控制四条评测轨道（T1–T4），并按八项能力维度（C1–C8）组织，适配 VLM、视频生成、GWM、WAM、VLA 五种模型范式。核心机制是协议驱动的解耦集成：模型与基准各自声明协议，框架执行前校验兼容性、编排隔离运行环境、支持按样本断点续跑并记录可溯源的评分证据。需要 Python 3.10+，以 pip 从源码安装并提供 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四条评测轨道共用同一声明与调用接口（T1–T4、C1–C8）
- 协议驱动：新增模型/基准/协议无需改动匹配与执行逻辑
- 按样本 ID 断点续跑，保存哈希校验的可溯源评分证据
- 基准可在自有后端复用官方模拟器与判分器

## 适用场景

- 在统一框架下评测视觉问答、视频生成与机器人控制模型
- 跨机器拆分生成与评分阶段（--skip-score / --score-from）
- 为新模型或基准编写适配器并接入评测体系
- 对比同一架构不同 checkpoint 的评测表现

## 场景标签

`模型评测` `视频生成` · 领域:评测与运维

## 证据(README 行号)

> L12: **WorldAAKit** is the open-source evaluation toolkit implementing **WorldAA** (World Artificial Analysis) — a unifi
> L20: - 🎯 **One interface across four evaluation tracks.** Visual understanding, media generation, interactive world resp
> L33: - **Independent integration** relies solely on shared protocols. If a model implements at least one protocol accept

## 星数曲线

```mermaid
xychart-beta
    title "MassLab-SII/WorldAAKit 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 67 --> 266
    line [83, 141, 180, 213, 250]
```

2026-12-12 83 → 2026-12-16 250（+167）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `c7fa317414bc` · [字段定义](../../DATASET.md)*
