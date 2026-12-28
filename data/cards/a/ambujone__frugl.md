# ambujone/frugl

⭐ 20 · Rust · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ambujone/frugl) · [官网](https://ambujone.github.io/frugl/) · 个人维护

**在笔记本上训练自己的小模型的语言与编译器，无需云 GPU 和 API key**

frugl 是一种用于训练 LLM 的编程语言和编译器：用户从 CSV/JSONL/文件夹生成训练任务（frugl new），在本机 CPU 或自有 GPU 上训练（支持 LoRA），再用 score/chat/serve 使用模型。训练前用编译器计算内存占用（frugl fit），训练在本地进行、数据不外发。可通过 brew 安装，也提供 Colab 免费笔记本；serve 兼容 OpenAI API 格式，并支持导出到 Ollama 运行。作者同时提供免费的团队试点服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件描述整个模型，训练前预知内存占用（frugl fit 给出计划内存）
- CPU 可训练：60 条样例约 2 分钟完成小模型分类训练
- frugl serve 在 127.0.0.1:8080/v1 提供 OpenAI API 兼容接口
- frugl app 网页上传表格并训练；支持 GRPO 奖励式训练与编码代理技能集成

## 适用场景

- 在自己的笔记本电脑上用少量样例训练一个执行单一任务的模型
- 把重复调用的任务分流到本地小模型以降低 API 支出
- 在气隙计算机上完成训练与推理，数据不出内网
- 让编码代理（Claude Code/Codex/Cursor）代为训练和评测文本分类模型

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L50: - **Under it is a compiler.** You write the whole model in one file
> L74: frugl new receipts.csv --job fields --model Qwen/Qwen3-0.6B -o receipts
> L121: frugl app

## 星数曲线

```mermaid
xychart-beta
    title "ambujone/frugl 星数(近 9 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 4 --> 21
    line [5, 9, 10, 14, 16, 18, 19, 20, 20]
```

2026-12-13 5 → 2026-12-28 20（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `90dd076a4f4a` · [字段定义](../../DATASET.md)*
