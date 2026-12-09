# google-deepmind/reaf-sim

⭐ 31 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/google-deepmind/reaf-sim) · [官网](https://reaf-sim.readthedocs.io/) · 组织维护

**面向机器人 sim-to-real 工作流的 MuJoCo PyTorch 仿真框架**

由 MuJoCo 团队构建的 PyTorch 仿真框架，基于 MuJoCo 与 MuJoCo Warp，并使用机器人环境编撰框架（REAF）。针对 sim-to-real 机器人工作流设计：将硬件与传感器 I/O（DeviceLayer）与任务逻辑（TaskLayer）解耦，TaskLayer 不访问特权仿真状态，使仿真工作流可迁移到真实硬件。提供 GPU 上多并行环境（warp 后端）与相机 RGB 观测渲染，遵循 GDM Robotics Environment 接口，从 PyPI 安装，提供文档、示例与 Colab 入口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DeviceLayer/TaskLayer 解耦，TaskLayer 无特权仿真状态访问以支持 sim-to-real 迁移
- GPU 上通过 warp 后端并行运行 16 个环境并渲染相机 RGB 观测
- 遵循 GDM Robotics Environment 接口，提供文档、示例与 Colab 快速上手
- 基于 MuJoCo 与 MuJoCo Warp 构建

## 适用场景

- 为机器人策略训练编写仿真环境并迁移到真实硬件
- 在 GPU 上并行运行多环境并采集视觉 rollout 数据
- 按 GDM Robotics Environment 接口接入现有机器人 RL 工具链

## 场景标签

 · 领域:机器人/仿真

## 证据(README 行号)

> L9: `reaf-sim` is a PyTorch simulation framework built by the MuJoCo team on top of MuJoCo and MuJoCo Warp, and using th
> L11: `reaf-sim` is designed explicitly for sim-to-real robotics workflows. To achieve this, we decouple hardware and sen
> L31: For a quick preview into `reaf-sim`, let's create an environment controlling a cartpole alongside a camera renderin

## 星数曲线

```mermaid
xychart-beta
    title "google-deepmind/reaf-sim 星数(近 13 点)"
    x-axis ["2026-11-10", "2026-11-12", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-04", "2026-12-09"]
    y-axis "stars" 16 --> 32
    line [17, 19, 20, 22, 23, 24, 25, 26, 27, 29, 30, 31, 31]
```

2026-11-10 17 → 2026-12-09 31（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `aa5d34313c90` · [字段定义](../../DATASET.md)*
