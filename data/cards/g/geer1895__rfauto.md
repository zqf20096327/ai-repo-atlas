# geer1895/rfauto

⭐ 55 · Python · GPL-3.0 · 推送 2026-11-17 · [GitHub](https://github.com/geer1895/rfauto) · 个人维护 · 中文 README

**给 RF/微波工程师的可复现设计自动化流程，AI 经 MCP 驱动**

将射频/微波设计流程组织为可复现的自动化循环：由闭式物理公式生成器件初版尺寸，通过适配层驱动 16 种仿真通道（HFSS、ADS、openEMS、COMSOL、Meep、Q3D、ngspice 等），经质量门检查数值伪影后做尺寸优化，输出带来源标注的报告。核心机制包括 76 个参数化器件模板、340 个确定性计算器、87 个校准锚点及四态工件新鲜度校验。AI 部分通过 MCP 提供 208 个工具，由 Claude Desktop、Cursor 等外部客户端驱动；声明约束为物理数值只来自确定性内核与求解器。核心路径无需商业许可即可运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 16 个仿真通道统一适配层，商业引擎为可选扩展，核心用内置 fake 通道免许可
- 六类质量门（端口语义/网格伪影/物理不变量/跨引擎仲裁等）显式判定 FAIL
- 87 个校准锚点分层标注证据强度，18 个含双引擎对比
- MCP 暴露 208 个工具与 17 个资源，Agent 修改须经验证门

## 适用场景

- 免许可快速跑通射频器件仿真与调参流程
- 对 HFSS/openEMS 等引擎结果做质量门与跨引擎校验
- 让 AI 助手经 MCP 自动驱动仿真、调优与报告生成
- 无人值守的批量优化与远程计算服务器调度

## 场景标签

 · 领域:EDA/射频工程自动化

## 证据(README 行号)

> L12: **rfauto turns RF/microwave design from "draw, wait for the solver, copy
> L155: **208 MCP tools** and 17 resources: Claude Desktop, Cursor or your own agent can
> L182: **Requirements**: Python 3.10–3.12 (`python --version`). No commercial tool is

## 星数曲线

```mermaid
xychart-beta
    title "geer1895/rfauto 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-08"]
    y-axis "stars" 41 --> 56
    line [42, 43, 44, 45, 47, 49, 51, 52, 53, 54, 55, 55]
```

2026-11-08 42 → 2026-12-08 55（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `97e4d022395c` · [字段定义](../../DATASET.md)*
