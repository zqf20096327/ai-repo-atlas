# localstack-ai/callosa

⭐ 12 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/localstack-ai/callosa) · 个人维护

**给本地 LLM 提供实时内心独白与记忆注入的 CPU 代理**

面向本地运行的 LLM 的旁路代理：拦截模型的 <think> 流式输出，在模型犯错前注入保存的相关记忆，检测过度思考循环并促使模型收尾。核心机制为约 18 ms 的 CPU 过滤器（174 MB ONNX）加可选的 610 MB CPU 句子蒸馏器，全程不占用 GPU VRAM。以 OpenAI 兼容代理形式部署在本地端口，agent 与应用无需修改代码即可接入。安装方式为一键脚本或 cargo 源码编译；附带 Studio 图形界面与测试报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 监视 <think> 流并在决策前注入相关保存记忆
- CPU-only 过滤器约 18 ms（174 MB ONNX），0 GPU VRAM
- OpenAI 兼容 drop-in 代理，agent 代码零修改接入
- 检测无进展的过度思考循环并促成收尾

## 适用场景

- 给本地 agent 挂记忆代理减少跑偏与重复提醒
- 在无 GPU 环境下增强本地模型推理记忆
- 缩短模型空转循环文本、降低响应冗余

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Real-time inner-voice proxy for local LLMs — runs 100% on CPU (0 GPU VRAM).
> L13: - **Drop-in OpenAI proxy:** Point any agent or app at `http://127.0.0.1:8790/v1` — zero agent code changes.

## 星数曲线

```mermaid
xychart-beta
    title "localstack-ai/callosa 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-27", "2027-01-02"]
    y-axis "stars" 5 --> 13
    line [6, 10, 11, 12, 12]
```

2026-12-21 6 → 2027-01-02 12（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `dae2b136bcd8` · [字段定义](../../DATASET.md)*
