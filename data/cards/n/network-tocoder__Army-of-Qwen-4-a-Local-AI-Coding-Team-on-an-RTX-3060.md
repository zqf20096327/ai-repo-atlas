# network-tocoder/Army-of-Qwen-4-a-Local-AI-Coding-Team-on-an-RTX-3060

⭐ 7 · Python · 推送 2026-12-22 · [GitHub](https://github.com/network-tocoder/Army-of-Qwen-4-a-Local-AI-Coding-Team-on-an-RTX-3060) · 个人维护

**云编排+本地 Qwen worker 在 RTX 3060 上组队写代码的套件**

配套视频的项目工具包：云端 Antigravity 作编排者规划任务，本地 Qwen4（12 GB 显卡上的 qwen4-35b-a3b）作为多个 worker 写代码，judge/score.py 按答案比对输出判分。包含编排者规则、worker 规则、接口契约、PowerShell 委派脚本与样例账单，演示项目为银行流水转 Excel 的 StatementSnap（939 行代码全部由本地模型生成）。流程：安装 Strata 引擎与 OpenCode，配 64K 上下文，按任务顺序委派并校验。附单机基准表与踩坑清单（VRAM、上下文、GGUF 不支持等）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 云编排者规划任务，本地 Qwen4 worker 写代码，judge 脚本逐步校验
- ORCHESTRATOR_RULES/AGENTS/CONTRACT 四件套约束多 agent 分工
- 多引擎 tok/s 对比数据（llama.cpp/Strata/Basalt-Ampere）与 Windows 委派脚本
- 样例账单数据与 95%/80% 的行级判分门槛

## 适用场景

- 在单张 12 GB 显卡上跑多 agent 编码团队
- 搭建银行流水 PDF/照片转 Excel 的流水线
- 参考其规则与契约模式组织本地模型协作写码

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L10: A cloud model plans the work. A local Qwen 4 on a 12 GB card writes the code. A judge checks every step.
> L31: |Orchestrator rules|`ORCHESTRATOR_RULES.md`|Never write code. Delegate one small task at a time. Check every result
> L79: ### 2. OpenCode (the workers)

## 星数曲线

```mermaid
xychart-beta
    title "network-tocoder/Army-of-Qwen-4-a-Local-AI-Coding-Team-on-an-RTX-3060 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 6 --> 8
    line [7, 7]
```

2026-12-24 7 → 2026-12-26 7（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 low · 依据 README sha `5a474667a703` · [字段定义](../../DATASET.md)*
