# jpezzulli/pennyroyal

⭐ 241 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/jpezzulli/pennyroyal) · [官网](https://msoexpert.com) · 个人维护

**在 RTX PRO 6000 上运行 Qwen/Mistral 长上下文推理的引擎**

从 SGLang 派生的推理引擎，面向在一到两块 NVIDIA RTX PRO 6000 Blackwell GPU 上运行 Qwen3.8 Flash-Next（最长 524,288 token 请求）与 Mistral 5 Nano（最长 1,048,576 token）两个模型，用于长对话、编码 agent 与工具调用。关键机制包括 MXFP4/MXFP8 专家权重执行、FP8 KV 缓存、NEXTN 预测头的投机解码、HiCache 主机/磁盘缓存实现重启后恢复会话，以及稀疏注意力索引。提供原生安装脚本与 Docker 镜像两种运行方式，README 附带多组吞吐与首 token 延迟实测数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单卡最长支持 1,048,576 token 请求（Nano），跨重启可复用磁盘缓存的历史
- 基于检查点内置预测头的原生投机解码，支持 64K FR-Spec 编码词表
- 单卡支持 7-8 个并发请求槽位，多请求聚合吞吐的实测数据以表格给出
- 原生启动脚本与 ghcr.io Docker 镜像两种部署路径，支持配置向导

## 适用场景

- 在一到两块 RTX PRO 6000 上本地运行长上下文大模型推理
- 为编码 agent（如 Claude Code、Codex）提供长前缀的本地推理后端
- 需要重启后恢复长对话并继续分支编辑的工作流

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Penny Royal is an SGLang-derived inference engine for long conversations, coding agents and tool use on one or two N
> L11: The same native install or Penny Royal image runs either model. Pick one at startup. Both answer to `pennyroyal` by

## 星数曲线

```mermaid
xychart-beta
    title "jpezzulli/pennyroyal 星数(近 8 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 219 --> 243
    line [221, 226, 230, 231, 230, 236, 241, 241]
```

2026-12-20 221 → 2026-12-29 241（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `bbdbce5aa694` · [字段定义](../../DATASET.md)*
