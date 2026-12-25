# uw-biorobotics/IKBT

⭐ 222 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/uw-biorobotics/IKBT) · [官网](https://www.jair.org/index.php/jair/article/view/11592) · 组织维护

**为机械臂研究者生成逆运动学符号/混合闭式解的 Python 包**

IKBT 是一个 Python 系统，用行为树做动作选择，为机械臂逆运动学问题生成闭式解：优先符号解，失败时回退到两种混合（符号+数值）求解器——单变量法将问题化为 1 维搜索，混合法用阻尼最小二乘对真实臂做数值精修。解以 LaTeX、Python 和 C++ 代码输出，3.0 版新增三种 IK 模式（symbolic/checked/repaired）处理退化位姿，并自动生成退化条件报告；已在 Puma、C-Arm、Raven-II 上验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 行为树按序尝试三种求解器（符号/单变量/混合数值）
- 三种 IK 模式处理公式退化位姿，报告列出各退化条件及是否为臂奇异
- 输出 LaTeX、Python 与 C++ 三种形式，生成代码经闭环测试验证
- 提供行为树图示与 --long 详细报告选项

## 适用场景

- 为自建的机械臂 URDF/DH 模型求取闭式逆运动学解
- 生成的 Python/C++ 代码嵌入机器人控制程序
- 排查 IK 公式在特定位姿下的退化与奇异问题

## 场景标签

`科研工具` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L2: A python based system for generating closed-form solutions to the manipulator inverse kinematics problem using
> L3: behavior trees for action selection.
> L62: * The top level of the BT automatically tries the three

## 星数曲线

```mermaid
xychart-beta
    title "uw-biorobotics/IKBT 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-13", "2026-12-19", "2026-12-25"]
    y-axis "stars" 220 --> 223
    line [222, 221, 222, 222]
```

2026-11-26 222 → 2026-12-25 222（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `e141046c9a96` · [字段定义](../../DATASET.md)*
