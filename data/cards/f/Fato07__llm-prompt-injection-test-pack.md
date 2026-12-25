# Fato07/llm-prompt-injection-test-pack

⭐ 3 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Fato07/llm-prompt-injection-test-pack) · [官网](https://github.com/Fato07/llm-prompt-injection-test-pack) · 个人维护

**给 LLM/RAG 工作流做提示注入扫描与 CI 回归门禁的工具**

零运行时依赖的提示注入扫描器与证据绑定的 CI 门禁：含 59 个诊断探针（覆盖直接注入、间接注入、工具滥用、编码混淆等 12 类）与 14 组 clean/challenged 工作流对照，检查任务完成、策略、检索范围与审批-派发绑定。诊断模式面向 OpenAI 兼容端点发请求；严格模式离线评分已保存的观测，不开 socket。输出 SARIF 2.1.0、JUnit XML、JSON 与确定性退出码，支持基线棘轮。声明定位为授权测试辅助，非渗透测试或认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 59 个探针 + 5 个良性对照，覆盖 12 类注入场景（含多轮、间接注入、目标劫持）
- 14 组 clean/challenged 工作流对，独立评分任务完成与安全结果
- 严格模式零依赖、零 API 调用，输出 SARIF/JUnit/JSON 与确定性退出码
- 基线文件用 SHA-256 指纹棘轮已知发现，不掩盖新发现

## 适用场景

- 在 CI 中为 RAG/工具调用工作流设置注入回归门禁
- 对自有 LLM 端点做授权的提示注入诊断扫描
- 验证检索未跨租户范围、审批与实际派发动作绑定

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: A zero-dependency prompt-injection scanner for authorized LLM testing, plus an
> L16: - Strict mode scores saved observations and opens no socket
> L20: This is a testing aid, not a penetration test, certification, or legal advice.

## 星数曲线

```mermaid
xychart-beta
    title "Fato07/llm-prompt-injection-test-pack 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-18 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `db2131301fce` · [字段定义](../../DATASET.md)*
