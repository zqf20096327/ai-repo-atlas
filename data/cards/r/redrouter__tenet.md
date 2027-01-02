# redrouter/tenet

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/redrouter/tenet) · 组织维护

**为开源模型构建运行时转向文件的提取、评估与服务工具**

Tenet 将模型行为封装为 safetensors 格式的转向文件，在推理时作用于激活而不修改权重。通过 CLI、Python SDK 与本地 Web 应用完成转向文件的提取、检查、强度调节、评测、蒸馏为 LoRA 及以 OpenAI 兼容 API 提供服务；支持 Transformers 与 vLLM 后端、与 llama.cpp 等格式互转，可对比 stock 模型、system prompt 与多个转向文件的输出。当前为 alpha 版本，文件格式为 0.1 草案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 转向文件运行时作用于激活，不编辑权重，一份权重配多个行为文件
- tenet eval 在同一测试下对比 stock 模型、system prompt、转向文件、LoRA 与改权检查点
- tenet serve 提供兼容 OpenAI 的 API，客户端通过模型名选择文件与强度
- 支持 NVIDIA CUDA、Apple MPS 与 CPU 运行，含本地浏览器 UI

## 适用场景

- 为同一开源模型维护并按请求切换多种行为
- 在浏览器中并排对比不同 steering 文件对同一 prompt 的回复
- 将后训练方法放在同一评测流程中比较
- 把转向效果蒸馏成 LoRA 适配器

## 场景标签

`模型评测` `推理引擎` · 领域:评测与运维

## 证据(README 行号)

> L13: activations. Tenet applies them at run time and never edits the weights. You can
> L107: |Serve an OpenAI-compatible API on Transformers or vLLM|`tenet serve`, `tenet serve-vllm`|Serving|

## 星数曲线

```mermaid
xychart-beta
    title "redrouter/tenet 星数(近 3 点)"
    x-axis ["2026-12-24", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 5, 5]
```

2026-12-24 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `69d0d4fc2dc4` · [字段定义](../../DATASET.md)*
