# mapleleavessssssss-wq/vivado-mcp

⭐ 188 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/mapleleavessssssss-wq/vivado-mcp) · [官网](https://pypi.org/project/vivado-mcp/) · 个人维护 · 中文 README

**MCP 服务器：让 Claude Code/Codex 操作本地 Vivado 做 FPGA 开发**

以 MCP 服务器形式提供，让 AI 助手通过自然语言驱动本机 Vivado：运行综合、实现、生成与下载比特流，读取时序/利用率/IO 报告，检查与自动修补 XDC 约束，查询 VCD 波形。内置 32 个工具、18 种 Vivado 错误编号的修复步骤、11 个工作流 Prompt 与 doctor 环境自检，报告先转 JSON/摘要再交给 AI。需 Windows/Linux、Python 3.10+ 且 Vivado 在同一台机器，主要支持 Vivado 2019.1。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 32 个精选工具与 11 个工作流 Prompt，覆盖综合到烧板流程
- 18 种 Vivado 错误编号内置原因与修复步骤，时序/严重警告中文诊断
- gui/tcl/attach 三种连接方式，耗时综合实现可后台运行
- doctor 环境自检，修改 Vivado 启动脚本前自动备份并可 uninstall 撤销

## 适用场景

- 让 AI 解释实现失败与报错原因并给出修改办法
- 排查时序违例：时钟偏斜、高扇出、跨时钟域等逐项分析
- 烧板前检查布线、时序与严重警告是否通过
- 批量或 CI 场景下用 tcl 模式无图形界面运行流程

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: **vivado-mcp 让 AI 助手直接操作你电脑上的 Vivado。**
> L12: 装好以后，在 Claude Code 或 Codex 里用平常说话的方式提要求就行。AI 会去跑综合和实现、分析时序、检查约束、把比特流下载到板子上。遇到报错，它会解释原因，并给出修改办法。
> L113: |设计流程|`run_synthesis` `run_implementation` `get_run_progress` `generate_bitstream` `program_device`|

## 星数曲线

```mermaid
xychart-beta
    title "mapleleavessssssss-wq/vivado-mcp 星数(近 10 点)"
    x-axis ["2026-11-27", "2026-12-03", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-24", "2026-12-26"]
    y-axis "stars" 179 --> 189
    line [180, 181, 180, 181, 182, 183, 185, 186, 187, 188]
```

2026-11-27 180 → 2026-12-26 188（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e82543c26763` · [字段定义](../../DATASET.md)*
