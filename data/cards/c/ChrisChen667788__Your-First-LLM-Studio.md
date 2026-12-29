# ChrisChen667788/Your-First-LLM-Studio

⭐ 79 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/ChrisChen667788/Your-First-LLM-Studio) · [官网](https://github.com/ChrisChen667788/Your-First-LLM-Studio/blob/main/docs/README.md) · 个人维护 · 中文 README

**在自己的任务上比较本地 LLM 的评测工作台**

一个本地 LLM 评测与比较工具：用户连接 Ollama、LM Studio、MLX 网关等本地服务，在自己的任务包上对比模型、量化与 LoRA 适配器，报告逐题原答、耗时、正确性与并行负载表现；可保存失败用例并在新模型上复测，输出建议切换/保留/补充证据的判定。支持匿名盲评、多语言任务导入（Belebele、MMMLU）、MATH-500 与 Math-Verify 复算。升级评测仅接受本地目标；远程聊天与基准调用会将内容发送到设备外并可能产生费用。需 Git 与 Node.js 22.13+ 从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 在用户自有任务上对比模型、量化与 LoRA，逐题展示原答与耗时
- 保存失败用例并在新模型发布后复测，报告给出切换/保留/补证据建议
- 并行负载测试：测量正确率、吞吐与首字延迟（P50）等指标
- 匿名盲评界面与多语言任务导入（Belebele、MMMLU 本地文件）

## 适用场景

- 换新模型前用自己的任务验证它是否修复了旧错误
- 评估量化或 LoRA 微调在关键任务上是否可用
- 测量本机在并发请求下的正确率与延迟表现
- 对写作/翻译/代码答案做匿名盲评后再揭示模型身份

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Will the next local model fix the mistakes you care about?** Compare models, quantizations and LoRA adapters on yo
> L165: |Ollama or LM Studio|Start the server, then connect from the upgrade page. Check that a model returns visible text
> L167: |GGUF, llama.cpp, LocalAI, vLLM or SGLang|Load weights in a compatible server. Check loopback discovery and stream

## 星数曲线

```mermaid
xychart-beta
    title "ChrisChen667788/Your-First-LLM-Studio 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-29"]
    y-axis "stars" 78 --> 83
    line [81, 82, 81, 79, 79]
```

2026-11-30 81 → 2026-12-29 79（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `2d1f6c303680` · [字段定义](../../DATASET.md)*
