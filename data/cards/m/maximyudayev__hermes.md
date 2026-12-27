# maximyudayev/hermes

⭐ 17 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/maximyudayev/hermes) · [官网](http://yudayev.com/hermes/) · 组织维护

**分布式多模态生理传感与边缘 AI 闭环医疗框架**

面向医疗与健康可穿戴场景的实时数据采集框架：在本地网络内跨多台异构主机（如 Raspberry Pi、LattePanda、动捕系统 PC）同步连续采集传感器与高分辨率相机数据，边采集边以 PyTorch 模型做边缘 AI 流处理，数据按 MKV/MP4 与 HDF5 持续落盘。提供商用传感器即插即用集成、自定义设备扩展模板与 PyTorch 模型包装器，系统行为由 YAML 配置文件定义，配套 PyQt6 标注仪表盘 PysioViz，经 uv/pypi 安装。部分子包依赖设备厂商软件且限特定平台。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨分布式主机同步采集多模态数据，落盘为 MKV/MP4 与 HDF5
- 提供 PyTorch AI 模型的即插式包装器用于边缘实时流处理
- 商用传感器/设备以 pysio-hermes-<name> 子包形式独立安装
- YAML 配置驱动 Producer/Consumer/Pipeline 与多主机连接

## 适用场景

- 智能假肢的步态意图实时预测数据采集
- 帕金森冻结步态患者的实时节律提示闭环系统
- 康复外骨骼的个性化助力等级调节实验
- 多传感器生理数据的同步采集与标注（PysioViz）

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L24: HERMES offers out-of-the-box streaming integrations to a number of commercial sensor devices and systems, high reso
> L118: HERMES is a "Ship of Theseus"[^1] of ActionSense that started as a fork and became a complete architectural rewrit

## 星数曲线

```mermaid
xychart-beta
    title "maximyudayev/hermes 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-28 17 → 2026-12-27 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ef3509b33bce` · [字段定义](../../DATASET.md)*
