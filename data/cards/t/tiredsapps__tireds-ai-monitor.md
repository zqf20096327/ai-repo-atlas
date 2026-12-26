# tiredsapps/tireds-ai-monitor

⭐ 3 · C# · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/tiredsapps/tireds-ai-monitor) · 个人维护

**本地 AI 引擎的实时监控面板与基准测试工具**

面向 Windows 用户的开源桌面应用：指向本机运行的 AI 引擎（Ollama、llama.cpp、Strata、Basalt 等），提供实时速度仪表、引擎自报告状态视图（HOOD）、读写速度基准与 57 个质量任务评分、多组合对比测试（Shootout）以及带人设的聊天窗口。全部本地运行，无账号、无遥测。引擎与模型不随应用附带，需用户自行安装；支持图像生成依赖本机的 SwarmUI/ComfyUI 等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 实时仪表：tokens/s、首字时间、显卡温度/负载/功耗/内存，标注每个数值来源
- 基准与质量检查：500–100K token 固定提示词，57 个由代码评分的质量任务
- Shootout 对比测试：遍历模型×引擎×上下文长度组合并给出结果表与图表
- 聊天人设与实验性 Workspace（受限 Windows 账户内运行构建）

## 适用场景

- 监控本机 Ollama/llama.cpp 的生成速度与显存占用
- 对比不同模型、引擎和上下文设置的本地推理表现
- 用本地模型进行带人设的离线聊天
- 为本地 LLM 跑读写速度与质量基准

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **A free, open-source Windows app to run, watch, test and chat with your own local AI.**
> L8: on your PC (Ollama, llama.cpp, Strata, Basalt and others) and you get live speed dials, a look under the hood, a
> L9: benchmark and quality check, a head-to-head "Shootout" to find your fastest setup, and a chat window with personas.

## 星数曲线

```mermaid
xychart-beta
    title "tiredsapps/tireds-ai-monitor 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8141f06eacda` · [字段定义](../../DATASET.md)*
