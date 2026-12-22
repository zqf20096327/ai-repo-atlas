# aditya-ramabadran/drivingbench_harness_code

⭐ 69 · Python · MIT · 推送 2026-11-22 · [GitHub](https://github.com/aditya-ramabadran/drivingbench_harness_code) · [官网](https://drivingbench.com) · 个人维护

**让 AI 模型通过 MCP 工具在封闭场地低速驾驶真实汽车的测试装置**

运行于 comma 设备与 openpilot 之上的研究软件装置：向支持 MCP 的聊天应用（Codex、Claude Code、Cursor）提供一个含 observe、set_motion、stop_now 三个工具的服务器，无聊天应用的模型与训练策略经笔记本上的 runner 循环以相同接口驾驶；openpilot 控制循环在实验模式下将控制权交给该装置的控制器，保留 openpilot 自身的限幅与安全路径，全部工具调用与遥测记录为可回放的 trace。附基于高斯泼溅的基准场地模拟器。限速默认 3 m/s，要求有人坐驾驶位随时可踩刹车，仅限封闭私有场地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器向聊天应用暴露 observe/set_motion/stop_now 三个驾驶工具
- runner 循环支持聊天模型、决策模型与经 HTTP 服务的训练策略（VLA）
- v1.1 起支持 Tesla Model 3（HW3 角度转向）与 Toyota 转矩转向车型
- 每次运行的帧、工具调用与遥测记录为可回放 trace，并提供场地模拟器

## 适用场景

- 在封闭场地上让 LLM 通过 MCP 低速驾驶真实车辆做基准测试
- 让训练好的驾驶策略与聊天模型走同一接口对比表现
- 用模拟器在无 comma 设备时运行基准课程
- 回放 trace 分析模型每一步决策与车辆遥测

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L6: Any chat app that speaks MCP (Codex, Claude Code, Cursor) gets one server,
> L7: `drivingbench_sandbox`, with three tools: `observe`, `set_motion`, `stop_now`;
> L9: a chat app, decision models and trained driving policies drive through the same interface from

## 星数曲线

```mermaid
xychart-beta
    title "aditya-ramabadran/drivingbench_harness_code 星数(近 8 点)"
    x-axis ["2026-11-23", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22"]
    y-axis "stars" 62 --> 70
    line [63, 64, 65, 66, 67, 68, 69, 69]
```

2026-11-23 63 → 2026-12-22 69（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `d82588b51995` · [字段定义](../../DATASET.md)*
