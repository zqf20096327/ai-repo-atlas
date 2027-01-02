# huggingface/lerobot-humanoid-hardware

⭐ 45 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/huggingface/lerobot-humanoid-hardware) · 组织维护

**给自制人形机器人的硬件复刻资产库：CAD/BOM/装配文档**

Hugging Face LeRobot 人形项目的硬件仓库，存放复刻双足平台所需实物资产：机械装配文档、制造文件与注记、电子接线与连接器映射、物料清单（BOM）、电机预装配调试工具。CAD 以 Onshape 为源，STL 按腿/躯干子装配拆分导出；BOM 提供机器可读 CSV 与人读表格，并给出分部件成本估算（约 2635.84 USD）。含人工与 Agent 的推荐启动顺序，运行时控制代码在独立的 lerobot-humanoid-runtime 仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Onshape 公开 CAD 为设计源，导出 75 个 STL 按子装配组织
- BOM 提供 CSV 与表格两种格式并附分部件成本估算
- 自包含电机调试脚本（commission_motor.py wizard）
- 给出人工+Agent 的六步构建启动顺序

## 适用场景

- 按 BOM 采购零件并 3D 打印复刻双足平台
- 装配前对每个电机做协议/ID 调试与运动检查
- 根据成本估算预算自制人形机器人的开销

## 场景标签

 · 领域:机器人/开源硬件

## 证据(README 行号)

> L3: Hardware repository for **LeRobot Humanoid**.
> L5: This repo stores the practical build assets needed to reproduce the robot hardware:
> L48: Runtime repository (robot model and control runtime) lives in:

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/lerobot-humanoid-hardware 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 44 --> 46
    line [45, 45]
```

2026-12-03 45 → 2027-01-02 45（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `a0e9e59c27d4` · [字段定义](../../DATASET.md)*
