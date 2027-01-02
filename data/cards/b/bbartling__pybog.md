# bbartling/pybog

⭐ 23 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/bbartling/pybog) · 个人维护

**把 CDL 控制序列编译为 Niagara .bog 母线的 Python 工具**

pybog 读取 CXF（modelica-json 生成的 JSON-LD）或 CDL-JSON 输入，生成由 stock kitControl 块组成的 Niagara 母线文件夹及输入输出说明，不依赖自定义 Niagara 模块。提供 exploratory 与 commissioning 两种策略：前者写入并列出差异，后者拒绝已知不匹配的序列。覆盖 Buildings v14 的 132 个 elementary 类，附带覆盖率追踪表、CLI（pybog convert）与 Python API，支持 --param 设置无默认值的序列参数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 CXF（JSON-LD）或 CDL-JSON 并生成 Niagara .bog 母线
- exploratory/commissioning 双策略：写入并列差异或拒绝已知不匹配
- 覆盖 Buildings v14 132 个 elementary 类，附覆盖率追踪表
- 提供 CLI（pybog convert）与 Python API（bog_builder）两种用法

## 适用场景

- 把 ASHRAE 231 CDL 控制序列转成 Niagara 工程可用的 kitControl 母线
- 在部署到实际 station/JACE 前检查 CDL 与 stock 块之间的差异
- 需要无默认值参数的序列在转换时通过 --param 传入

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: Translate CDL control sequences (ASHRAE Standard 231) into Niagara `.bog` wire sheets.
> L23: |Agents|AGENTS.md · CONTRIBUTING.md|

## 星数曲线

```mermaid
xychart-beta
    title "bbartling/pybog 星数(近 7 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-19", "2026-12-31", "2027-01-02"]
    y-axis "stars" 16 --> 24
    line [17, 18, 20, 21, 22, 23, 23]
```

2026-12-06 17 → 2027-01-02 23（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `843a784db61c` · [字段定义](../../DATASET.md)*
