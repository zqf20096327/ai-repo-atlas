# modelpath-dev/Distill

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/modelpath-dev/Distill) · [官网](https://github.com/modelpath-dev/Distill/discussions/23) · 组织维护

**在 Mac 上蒸馏小模型接管你重复交给 Claude/GPT 的任务**

本地蒸馏流水线：通过代理捕获 Claude Code / Codex 的请求与回复并脱敏存库，按任务类型分组（常见杂务直接识别，其余用本地嵌入模型聚类），用 mlx-lm 在 Apple Silicon 上训练 LoRA 适配器，并在留出集上以嵌入相似度、格式检查、代码可解析性三项指标评测，达标后经 approve 将该任务切换到本地模型运行（可回滚）。多步 agent 会话与被截断的回答不参与训练。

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

- 捕获代理自动改写 Claude Code / Codex 配置指向 localhost:7777，回复原样透传
- 任务聚类：常见杂务直接检测，其余由本地嵌入模型聚类为 cluster-N
- 评测门槛：match≥0.5、format≥98%、代码可解析≥95% 才允许切换
- gitleaks 规则脱敏、90 天原始捕获删除并覆写数据库文本

## 适用场景

- 让本地小模型代写重复性 commit message、docstring、lint fix
- 需要离线、数据不出本的代码辅助任务
- 批量蒸馏自己的大模型使用历史形成专属小模型

## 场景标签

`编码 Agent` `微调` · 领域:编码与开发

## 证据(README 行号)

> L7: Watch the work a big model does for you, train a small local model to copy it on
> L68: Trains a LoRA adapter for one task on the small model (with
> L36: `distill start` runs a capture proxy on `http://localhost:7777` (a launchd job) and offers to

## 星数曲线

```mermaid
xychart-beta
    title "modelpath-dev/Distill 星数(近 4 点)"
    x-axis ["2026-12-10", "2026-12-14", "2026-12-15", "2026-12-23"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-10 3 → 2026-12-23 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `c0618ec49c91` · [字段定义](../../DATASET.md)*
