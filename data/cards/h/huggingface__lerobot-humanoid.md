# huggingface/lerobot-humanoid

⭐ 286 · 推送 2026-12-28 · [GitHub](https://github.com/huggingface/lerobot-humanoid) · 组织维护

**可复现低成本人形机器人的多仓库工作区（设计到部署）**

将 LeRobot 人形机器人项目聚合为单一代码库工作区，包含五个独立 Git 子仓库：机械/控制协同设计（URDF 与优化实验）、硬件构建资料（BOM、STL、装配与接线）、机器人模型资产（MJCF/URDF）、运行时栈（标定、控制器、策略执行）以及基于 MJWarp 重放与 CMA-ES 的仿真参数辨识。硬件成本目标低于 5,000 美元，多数定制件支持 3D 打印，面向希望复现该机器人的研究者与开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个子仓库覆盖 CAD 设计、硬件 BOM/STL、模型资产、运行时与参数辨识
- 硬件成本目标低于 USD 5,000，多数机械件 3D 打印
- 基于真实数据重放与 CMA-ES 的关节级仿真参数辨识
- git clone 一条命令拉取全部子模块

## 适用场景

- 按 BOM 与装配文档复现一台低成本人形机器人
- 在仿真中验证标定与策略后再部署到实机
- 用实机日志辨识并改进仿真参数

## 场景标签

 · 领域:机器人

## 证据(README 行号)

> L15: Build an open and practical **low-cost humanoid robot** that people can reproduce.
> L41: |`lerobot-humanoid-runtime`|`huggingface/lerobot-humanoid-runtime`|Real robot + simulation runtime, calibration, po
> L53:  Make the robot move in simulation and on real hardware (controllers, calibration, policy execution, deployment flo

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/lerobot-humanoid 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-05", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-31"]
    y-axis "stars" 275 --> 287
    line [278, 277, 276, 278, 279, 280, 281, 282, 285, 286]
```

2026-12-01 278 → 2026-12-31 286（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `07bc77642007` · [字段定义](../../DATASET.md)*
