# jpezzulli/pennyroyal

⭐ 236 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/jpezzulli/pennyroyal) · [官网](https://msoexpert.com) · 个人维护

**面向个人开发者的 RTX PRO 6000 单/双卡长上下文本地推理运行时**

基于 SGLang 构建的推理运行时，针对一到两块 NVIDIA RTX PRO 6000 Blackwell GPU 运行 Qwen3.8 Flash-Next 与 Mistral 5 Nano（LeChonk）两个模型档位，支持 52 万至 100 万 token 的单请求上下文、MXFP4/NVFP4 量化权重、原生投机解码（NEXTN 头与 FR-Spec 编码词表）、8 个并发请求槽位，以及跨重启的磁盘 KV 缓存恢复与对话分支回放。通过引导式配置脚本或 Docker 镜像启动，附带测量数据与资格测试报告。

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

- 单卡可容纳最多 1,048,576 token 请求上下文与共享 KV 缓存池
- 支持 NVFP4/MXFP4 量化权重、FP8 KV 缓存与原生投机解码
- 磁盘缓存跨重启恢复对话，可编辑分支后回到原对话
- 提供引导配置脚本（configure-penny）与 Docker 镜像两种启动方式

## 适用场景

- 在单张或两张 RTX PRO 6000 上本地运行长对话与编码 agent 工作流
- 重启后恢复数百万 token 级别的缓存对话继续推理
- 为 Codex、Claude Code 等客户端提供本地长上下文后端

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: Penny Royal is an SGLang runtime for long conversations, coding agents and tool use on one or two NVIDIA RTX PRO 600
> L54: - **Editable launchers.** Both native recipes put the `sglang serve` settings together. Choose the number of active

## 星数曲线

```mermaid
xychart-beta
    title "jpezzulli/pennyroyal 星数(近 6 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-27"]
    y-axis "stars" 220 --> 237
    line [221, 226, 230, 231, 230, 236]
```

2026-12-20 221 → 2026-12-27 236（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e4e84216e831` · [字段定义](../../DATASET.md)*
