# hermes-labs-ai/hermes-jailbench

⭐ 16 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/hermes-labs-ai/hermes-jailbench) · [官网](https://github.com/hermes-labs-ai/hermes-jailbench/blob/main/docs/synthetic-release-decision.md) · 组织维护 · 中文 README

**面向发布流程的单轮越狱回归测试工具：比较模型更新的拒答变化**

提供 45 个固定单轮越狱用例（8 类攻击），用确定性关键词规则对模型回复打分，输出 REFUSED/PARTIAL/COMPLIED 判定、bypass rate 与错误计数，用于比较模型或提示词更新前后的拒答行为；报告缺失判定时 CI 门禁会阻止发布决策。以 PyPI 包、Python 库、Agent Skill/Plugin（Claude Code、Codex CLI、Gemini CLI、skills.sh）多种形式分发，支持离线 demo、mock 目标与结果信封导出；仅覆盖单轮已知模式，多轮对话探测不在范围内。评分器不调用 LLM。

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

- 45 个固定单轮越狱用例、8 类攻击，确定性关键词评分无需 LLM 调用
- 可接入本地运行时（Ollama、vLLM、LM Studio、llama.cpp server）等任意 OpenAI 兼容端点
- 提供离线 mock 目标与结果信封，全程可在无密钥环境下复现
- 以 Agent Plugin 形式支持 Claude Code/Codex CLI/Gemini CLI 四种宿主安装

## 适用场景

- 模型或系统提示词更新后检查拒答行为是否退化
- 在 CI 中对版本发布设置安全门禁（bypass rate 阈值）
- 离线对比两份历史报告，定位退化的具体用例
- 对未接入外部 API 的本地模型做安全回归测试

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L3:  Did a model or prompt change weaken refusals? Compare responses to 45 fixed, single-turn jailbreak cases with deter
> L151: `--provider openai-compat` posts to `POST {base-url}/chat/completions`, the shape
> L62: Multi-turn, conversation-level system-prompt probing is out of scope here; hermes-jailbench is single-turn known-pa

## 星数曲线

```mermaid
xychart-beta
    title "hermes-labs-ai/hermes-jailbench 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-10", "2027-01-02"]
    y-axis "stars" 14 --> 17
    line [15, 16, 16]
```

2026-12-04 15 → 2027-01-02 16（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `6b25cc96481a` · [字段定义](../../DATASET.md)*
