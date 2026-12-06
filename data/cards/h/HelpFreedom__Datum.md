# HelpFreedom/Datum

⭐ 62 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/HelpFreedom/Datum) · 个人维护

**面向工程师的 AI-first CAD 编辑器：agent 设计与计算，人负责指导**

以 Claude Code 为运行核心的工程设计编辑器：agent 根据人类的自然语言任务生成 Python 零件脚本并装配，每个参数声明来源（measured/assumed/derived/standard/chosen），执行装配、强度、止动、电机等检查，失败则自动修正。底层由 manifold3d 构建几何，fTetWild+P2 四面体做有限元，MuJoCo 做机构仿真，Electron+three.js 提供共享窗口；操作同时以 CLI 与 MCP 工具暴露。已验证环境为 Linux x86-64，无 agent 时仅是库与命令集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 参数来源追踪：measured/assumed/derived/standard/chosen，并提示需实测的关键量
- 有限元（P2 四面体、fTetWild 网格）输出区间结果并识别尖角特征
- MuJoCo 机构仿真：电机扭矩对比、干涉检测、GLB/MJCF/URDF 导出
- 所有 Datum 操作以 MCP 工具暴露，支持任何 MCP 兼容 agent 接入

## 适用场景

- 用对话生成可打印的结构件（卡扣盒、支架、定位托盘）
- 双舵机机械臂等机构的驱动校核与干涉仿真
- 3D 打印前检查壁厚、悬垂、桥接与层间强度
- 输出 3MF/STL、物料清单与装配说明进入生产

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **Инженерный ИИ-редактор: конструирует и считает ИИ-агент, человек ставит
> L12: Datum создан для агента. Его операции — это инструменты агента; проверки
> L17: агента Datum — это библиотека и набор команд, а не редактор.

## 星数曲线

```mermaid
xychart-beta
    title "HelpFreedom/Datum 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 0 --> 67
    line [3, 35, 45, 49, 54, 55, 59, 61, 62]
```

2026-11-25 3 → 2026-12-06 62（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `1b0148a0a7bf` · [字段定义](../../DATASET.md)*
