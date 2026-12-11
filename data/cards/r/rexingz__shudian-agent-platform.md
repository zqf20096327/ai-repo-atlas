# rexingz/shudian-agent-platform

⭐ 3 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/rexingz/shudian-agent-platform) · 个人维护 · 中文 README

**面向数电/FPGA 学习者的终端本地 AI Agent，自动生成 Verilog 并编译仿真**

以 TUI 形式运行的本地 Agent 平台：接入 Ollama 上的 Qwen2.5-Coder-7B，用户用自然语言提出要求后，平台按蒸馏自 7 个真实 Quartus 实验的 verilog-codegen 技能生成 Verilog 工程（RTL+testbench+qsf），自动调用 Quartus 编译并解析 .qmsg 错误做修复循环（≤3 轮），再经 ModelSim 仿真渲染波形 PNG，全程离线。另含 PyMuPDF 的 PDF 阅读技能，可读取实验指导书生成代码。限制：仅覆盖课程实验级小模块，复杂项目需人工复核；EDA 工具为可选，缺失时相关命令不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言到完整 Verilog 工程的全自动流水线：生成→编译→改错→仿真→波形
- 编译器闭环：Quartus 错误回喂模型 + 确定性修复 + 兜底 testbench
- verilog-codegen 技能从 7 个真实 Quartus 实验蒸馏，Markdown 技能按需注入
- 附 6 类任务能力评测：编译 6/6、接口 6/6、功能 4/6

## 适用场景

- 数字电子技术/FPGA 课程实验自动完成 Quartus 编译与 ModelSim 仿真
- 离线环境下用本地小模型自动编写 Verilog 工程
- 从 PDF 实验指导书直接生成代码
- 参考小模型+编译器反馈构建本地代码 Agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: 一句话：**在终端里说“在桌面创建一个全加器项目”**，平台会用本地 7B 代码模型生成
> L17: Verilog 工程（RTL + testbench + qsf），自动调用 Quartus 编译、ModelSim 仿真，
> L36: |**全自动流水线**|生成 → 编译 → 确定性修复/模型修复 → 仿真 → 波形，一条命令完成|

## 星数曲线

```mermaid
xychart-beta
    title "rexingz/shudian-agent-platform 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-10 3 → 2026-12-11 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `2577bf05cb67` · [字段定义](../../DATASET.md)*
