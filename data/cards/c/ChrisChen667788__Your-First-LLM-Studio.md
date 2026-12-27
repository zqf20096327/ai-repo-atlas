# ChrisChen667788/Your-First-LLM-Studio

⭐ 79 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ChrisChen667788/Your-First-LLM-Studio) · [官网](https://github.com/ChrisChen667788/Your-First-LLM-Studio/blob/main/docs/README.md) · 个人维护 · 中文 README

**在本地设备上用自己的任务对比测试 LLM 并验证 LoRA 收益**

面向本地 LLM 用户的评测工作台：以自己的任务（如会议改期、退款核对、代码报错）跑同一批题目对比多个模型，记录逐题答案与等待时间，保留旧错例在换模型时复测；支持复用上次题单、对比基座/挂载/卸载后的 MLX LoRA 适配器效果，并提供基准测试、设备检查、检索溯源等页面。通过 MLX 网关或连接 Ollama/LM Studio 等本地服务使用，也可配置远程 API 账号；升级评测仅限本地配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用自己的任务并排对比模型答案与首字/总等待时间
- 保留旧错例并在换模时沿用题单复测，估算补测调用次数
- MLX LoRA 验证：区分格式错误与业务值错误
- 内置 Belebele/MMMLU 本地题库目录，可下载公开测试

## 适用场景

- 换默认模型前用自己的题目复测旧错例
- 训练 LoRA 后核对适配器是否补上业务字段
- 在期限约束下测设备上模型答对率
- 并排阅读两模型对同一题的 JSON 输出

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Which local model is worth the wait?** Compare the same tasks on your device, read the answers and keep past failu
> L34: - **Run the same tasks again.** Reuse the last comparison, carry forward failures and see which results came from f
> L102: |Check an adapter|`/fine-tune` · Train or inspect an MLX adapter. Rerun a completed Studio job with its original f

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/Your-First-LLM-Studio 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-27"]
    y-axis "stars" 78 --> 83
    line [81, 82, 81, 79, 79]
```

2026-11-28 81 → 2026-12-27 79（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `946b2898ee77` · [字段定义](../../DATASET.md)*
