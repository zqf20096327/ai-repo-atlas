# huggingface/skills

⭐ 11,483 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/huggingface/skills) · [官网](https://huggingface.co) · 组织维护

**让 AI agent 使用 Hugging Face 生态的技能定义仓库**

Hugging Face 官方维护的 Agent Skills 仓库：以标准化 SKILL.md 格式打包指令、脚本与资源，供编码 agent 按任务加载。核心入口是 hf-cli 技能，覆盖 Hub 的模型/数据集/Spaces/Jobs 操作；另含 SageMaker 部署规划、GPU 显存估算（hf-mem）、视觉模型训练、TRL/Transformers 训练等十余个工作流技能。支持通过 Claude Code 插件市场、Codex 目录、Gemini CLI 扩展、Cursor 插件四条路径安装，客户端市场默认只暴露 hf-cli，其余经 hf skills add 按需安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hf-cli 技能从本地 CLI 生成，覆盖搜索模型、管理数据集、启动 Spaces、运行 Jobs 等全部 hf 命令
- 20 个左右工作流技能：SageMaker 部署、GPU 显存估算、视觉/语言模型训练、Gradio 构建等
- 兼容 Claude Code、Codex、Gemini CLI、Cursor 四种客户端安装路径，另提供 AGENTS.md 回退方案
- 遵循标准化 Agent Skills 格式，支持 Skills-over-MCP 动态发现

## 适用场景

- 让编码 agent 直接操作 Hugging Face Hub 下载上传模型和数据集
- 通过 agent 规划并执行模型到 SageMaker 的部署
- 估算 70B 模型所需 GPU 显存以选择运行环境
- 让 agent 编写模型训练与微调脚本

## 场景标签

`编码 Agent` `微调` `模型训练` · 领域:编码与开发

## 证据(README 行号)

> L3: Hugging Face Skills are definitions for AI/ML tasks like dataset creation, model training, and evaluation. The clien
> L5: The skills in this repository follow the standardized Agent Skills format.
> L12: In practice, skills are self-contained folders that package instructions, scripts, and resources together for an AI

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/skills 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 11283 --> 11496
    line [11300, 11327, 11336, 11340, 11342, 11348, 11353, 11356, 11360, 11363, 11364, 11366, 11376, 11383, 11390, 11400, 11408, 11414, 11417, 11422, 11437, 11457, 11469, 11471, 11475, 11479, 11479]
```

2026-11-08 11,300 → 2026-12-08 11,479（+179）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `fb56ec96c619` · [字段定义](../../DATASET.md)*
