# 2listic/realeval

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/2listic/realeval) · [官网](https://dualistic.it) · 个人维护

**测试模型能否胜任你的任务，给出通俗信任判定**

realeval 是一个 CLI 评测工具：用户给自己的任务（可由模型从文档草拟、CSV 转换或手写 JSONL），它对被测模型多次提问，并用任务衍生的陷阱（去除决定性文本、用户坚持错误答案、植入指令）做检查，最终输出 SAFE TO AUTOMATE / OK WITH REVIEW / DO NOT TRUST 等五档判定。支持通过 Ollama 跑本地模型，claude-/gpt-/gemini- 前缀走 API，另有 vllm 与 hermes 后端。全套 starter 任务（1,785 次回复）在笔记本上需数小时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五档通俗判定：SAFE TO AUTOMATE 到 DO NOT TRUST
- 陷阱检查：去除决定性文本、用户坚持错误答案、植入指令
- 新旧模型对比测试，不达标时以退出码 1 失败
- 支持 Ollama 本地模型与多家云 API 后端

## 适用场景

- 上线前判断能否放任模型独立完成我的任务
- 换模型时验证效果是否退化
- 从自己的文档/配置生成可自动判分的测试任务
- 测试自定义 system prompt 的可靠性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Can you trust this model with your tasks? Give realeval some tasks and a model. It asks each task several times, set
> L70: - **Models:** a plain name runs on Ollama. `claude-...`, `gpt-...` and `gemini-...` use their API (`uv tool install

## 星数曲线

```mermaid
xychart-beta
    title "2listic/realeval 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2027-01-01 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b151bb14acad` · [字段定义](../../DATASET.md)*
