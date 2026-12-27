# ambujone/frugl

⭐ 20 · Rust · MIT · 推送 2026-12-26 · [GitHub](https://github.com/ambujone/frugl) · [官网](https://ambujone.github.io/frugl/) · 个人维护

**在低内存设备上微调与运行 LLM 的语言与编译器**

frugl 是一门用于在限定内存内训练和运行 LLM 的小型编程语言及编译器：用户设定内存预算，运行前编译器估算训练步内存占用，不满足时拒绝并列出可使模型放下的 allow/accumulate 行；可重算激活、int8 优化器状态等手段压缩计划。模型与训练程序编译为 C、Metal 或 CUDA 代码。附带 frugl chat/serve/fit/new/train/plan/sample 等命令，serve 兼容 OpenAI 聊天 API。README 声明项目为 pre-alpha，目前适合笔记本上的小型模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- 编译前内存规划：超出预算即拒绝并指出需添加的配置行
- 生成 C、Metal 或 CUDA 代码，支持 8-bit 存储、激活重算与 LoRA/QLoRA
- frugl fit 仅读取模型 config.json 即可判断是否放得下，无需下载权重
- frugl serve 以 OpenAI 聊天 API 形式在本地提供模型

## 适用场景

- 在 16 GB MacBook Air 上对 Llama 3.2 1B 做全量微调
- 训练前判断某个 Hugging Face 模型能否放进本机内存预算
- 在 Kaggle 免费 16 GB GPU 上跑 Qwen3-8B 的 QLoRA 微调
- 让兼容 OpenAI API 的应用调用本地小模型

## 场景标签

`微调` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: frugl is a small programming language for training and running LLMs in the
> L40: training step and turns it into C, Metal or CUDA code. To save memory it can
> L46: made for OpenAI's chat API use them on your computer.

## 星数曲线

```mermaid
xychart-beta
    title "ambujone/frugl 星数(近 8 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4 --> 21
    line [5, 9, 10, 14, 16, 18, 19, 20]
```

2026-12-13 5 → 2026-12-27 20（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `dad4cc08e26b` · [字段定义](../../DATASET.md)*
