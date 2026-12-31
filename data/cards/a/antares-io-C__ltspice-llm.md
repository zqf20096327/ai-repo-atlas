# antares-io-C/ltspice-llm

⭐ 34 · Python · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/antares-io-C/ltspice-llm) · [官网](https://pypi.org/project/ltspice-llm/) · 个人维护

**让 LLM/Python 以 JSON 摘要方式驱动 LTspice 电路仿真**

Python 库，以无头方式运行 LTspice，读取 .meas 测量值、工作点与错误，将每条波形压缩为含 min/max/mean/RMS 与趋势点的 JSON 摘要；提供 10 个经官方 SDK 类型定义离线校验的工具 schema（OpenAI/Anthropic/Gemini/通用格式）与 handle_tool_call、AutonomousCircuitAgent 工具循环执行器。还支持参数扫描并行运行、闭环二分调参、E24 取整、环路/.fra 稳定裕度、规格校验、KiCad 走线寄生读取、原理图查看与 HTML 报告。库本身不连接任何模型提供商，也不读取 API key；工具描述与文档以土耳其语为主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无头运行 LTspice，输出波形 JSON 摘要与 .meas 结果
- 10 个离线 SDK 校验的工具 schema 与 handle_tool_call 执行器
- 检测 LTspice 静默误读的数值（1M 毫/兆混淆、µ 破损等）
- 读取 KiCad 板文件走线并转为 R/L/C 模型

## 适用场景

- 在 Python 脚本或 CI 中批量跑电路仿真参数扫描
- 给自己的 agent 挂上 LTspice 工具做电路设计与验证
- 对照规格自动判定仿真结果 PASS/FAIL
- 从仿真结果生成报告、幻灯片与动画 GIF

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Let your language model run LTspice.
> L11: ready-made tool schemas a model can build a circuit, simulate it, read the numbers and change values; the library
> L12: itself does not contact any model provider.
> L106: ltspice-llm is for programs that drive LTspice without a window:

## 星数曲线

```mermaid
xychart-beta
    title "antares-io-C/ltspice-llm 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-21", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 17 --> 35
    line [18, 25, 27, 28, 30, 29, 33, 34, 33, 34, 34]
```

2026-12-02 18 → 2026-12-31 34（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `eb88ad44080d` · [字段定义](../../DATASET.md)*
