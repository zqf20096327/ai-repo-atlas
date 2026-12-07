# jpezzulli/sglang-rtxpro6000

⭐ 217 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/jpezzulli/sglang-rtxpro6000) · [官网](https://msoexpert.com) · 个人维护

**单卡 RTX PRO 6000 上运行 Qwen3.8 Flash-Next 的 SGLang 派生推理运行时**

面向持有 NVIDIA RTX PRO 6000 Blackwell（SM120）单卡的用户，提供基于 SGLang 派生的本地 LLM 推理运行时：运行 Qwen3.8 Flash-Next NVFP4 检查点，配合原生 NEXTN 预测头与 FR-Spec 投机采样，支持最高 524,288 token 上下文、HiCache 系统内存缓存与 NIXL NVMe 持久化缓存（重启后恢复会话状态）。提供预构建容器与本地编译两种安装路径，附性能测量、资格测试与配置文档。LLM（Penny Royal）承担了大部分代码编写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单卡运行 Qwen3.8 Flash-Next NVFP4，最高 524,288 token 上下文
- HiCache（32 GB 系统内存）与 NIXL FILE 磁盘缓存，重启后恢复会话 KV 与 Mamba 状态
- FR-Spec 窄化草稿词表至 65,536 token，宽验证内核提升解码吞吐
- 预构建容器与本地源码编译两种安装方式，附带 beta 配置器

## 适用场景

- 家用服务器单卡上运行长对话与编码 agent
- 工具调用密集的 agent 工作流本地部署
- 跨重启恢复长会话缓存状态

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Run long conversations, coding agents, and tool-heavy workflows on one NVIDIA RTX PRO 6000 Blackwell. Penny Royal pa
> L48: ## Build and launch
> L126: The SGLang-derived source is Apache-2.0. Model checkpoints and third-party

## 星数曲线

```mermaid
xychart-beta
    title "jpezzulli/sglang-rtxpro6000 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-05", "2026-12-07"]
    y-axis "stars" 172 --> 221
    line [176, 195, 196, 199, 200, 201, 202, 204, 206, 212, 213, 214, 215, 217, 217]
```

2026-11-07 176 → 2026-12-07 217（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `1627d0df10f0` · [字段定义](../../DATASET.md)*
