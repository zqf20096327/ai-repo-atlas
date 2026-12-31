# LocalMaxxer/LocalMaxxer

⭐ 1,282 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/LocalMaxxer/LocalMaxxer) · [官网](https://LocalMaxxer.org) · 组织维护

**本地 LLM 推理与 Agent 桌面应用：8 GB 显卡离线跑大模型**

基于 Rust 与 Vulkan 的本地推理引擎，跨 Windows/macOS/Linux 运行 Hugging Face 上的模型，宣称在 8 GB 显存上以 100 tok/s 跑 Qwen 4、30 tok/s 跑 DeepSeek V4.1 Flash。内置双引擎（针对单模型手工调优的 Turbo 与通用引擎），采用 GPU/CPU 分工与 SSD 流式读取机制容纳超显存模型。附带 MaxxBot 定时机器人流水线、PC Maxxer 桌面操作代理与计划执行工具模式。提供安装包与一键终端安装脚本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust + Vulkan 引擎，支持 NVIDIA/AMD/Intel/Apple Silicon
- 双引擎：Turbo 手工调优 + General 跑 Hugging Face 全部模型，超出显存部分分流至 RAM 与 SSD
- MaxxBot 定时机器人可组环式流水线，读取/写入文件、运行命令、联网搜索
- PC Maxxer 以窗口元素（非截图）驱动桌面点击与输入，Esc 中止、敏感操作先询问

## 适用场景

- 在本地离线运行 Qwen 4 / DeepSeek 等模型进行对话与写代码
- 配置多个定时机器人自动完成检索、整理、写稿的夜间流水线
- 用语音或文字让模型代为操作 PC/Mac 上的应用
- 在 8 GB 显卡与 16 GB 内存上运行 700B+ 参数的量化模型

## 场景标签

`推理引擎` `AI 助手` `GUI 自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  LocalMaxxer: Qwen 4 At 100 tok/s And DeepSeek V4.1 At 30 tok/s On An 8 GB GPU
> L117: ## Run Any Model From Hugging Face
> L136:  Turbo Tuned by hand for one model at a time, with its own drafter wherever there is one The list above

## 星数曲线

```mermaid
xychart-beta
    title "LocalMaxxer/LocalMaxxer 星数(近 11 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 1409
    line [4, 5, 6, 12, 16, 134, 216, 279, 419, 1008, 1282]
```

2026-12-18 4 → 2026-12-31 1,282（+1,278）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `121df097d598` · [字段定义](../../DATASET.md)*
