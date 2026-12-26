# mikamikasuki/StreamingRUA

⭐ 65 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/mikamikasuki/StreamingRUA) · [官网](https://arxiv.org/abs/2612.37232) · 个人维护

**让机器人手臂在 LLM 思考/说话时仍可实时受控的控制器**

StreamingRUA 提供一套理论与控制器：机器人在 LLM 仍在思考、听或说话时持续运动，每个指令时刻计算单次运动仍可服务哪些请求，保留最可能集合并留出最大裕度。支持任意命名请求的模型，无需训练，Panda 规划耗时 0.52 ms。提供 filter_command、Pulse 等接口叠加到现有 VLA/MPC，附论文复现脚本。以 Python 3.11+ 包形式提供，Apache-2.0 许可，数据与图另以 CC BY 4.0 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 在 LLM 响应未到达期间持续规划，保留物理可选集合
- filter_command/Pulse 可叠加到现有 VLA、MPC 或滞后执行器
- 7 种机械臂（Fetch/Sawyer/Panda/UR5e/IIWA/Kinova3/Jaco）仿真验证
- 提供论文 67 个数字的复现脚本与公开实验记录

## 适用场景

- 语音指令流式输入下控制机器人手臂运动
- 为已有 VLA/MPC 控制器加上裕度保护
- 复现论文中的机械臂仿真实验数据

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L16: **StreamingRUA** is a theory and a controller for **streaming robot-use agents**: robots that move while an LLM is 
> L101: **What is a streaming robot-use agent?** A robot-use agent (RUA) is an LLM that operates a robot. It is streaming 

## 星数曲线

```mermaid
xychart-beta
    title "mikamikasuki/StreamingRUA 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 58 --> 66
    line [59, 65]
```

2026-12-25 59 → 2026-12-26 65（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a3e095a34ddb` · [字段定义](../../DATASET.md)*
