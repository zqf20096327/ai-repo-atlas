# IBM/ares

⭐ 91 · Python · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/IBM/ares) · [官网](https://ibm.github.io/ares/) · 组织维护

**给研究者与安全团队做 LLM 红队测试的编排框架**

IBM 开源的 LLM 红队测试编排框架：通过 YAML 配置或 Python API 编排攻击目标、攻击策略与评估方法（关键词匹配、LLM judge 等），对模型执行单轮与多轮攻击测试并生成统一报告。内置 20+ 插件（Garak、PyRIT、NeMo Guardrails、AutoDAN、CyberSecEval 等），覆盖 OWASP top-10 LLM 漏洞测试，支持本地模型与云 API 的多模型测试。提供 GUI（拖拽配置）、CLI 与 Jupyter notebook 三种使用方式，也可嵌入 CI/CD 流水线。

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

- 通过 YAML 配置编排 goals、strategies、evaluations 三类可插拔组件
- 20+ 内置插件（Garak、PyRIT、AutoDAN、CyberSecEval 等）
- 支持单轮与多轮攻击，聊天式可视化攻击对话与评估分数
- 提供 GUI、CLI 与 Python API 三种使用入口

## 适用场景

- 上线前测试客服聊天机器人是否会被攻击提取 PII
- 测量 Granite Guardian 等护栏对越狱攻击的拦截效果
- 研究中将自己的攻击方法与 20+ 已有方法基准对比
- 在 CI/CD 流水线中自动化安全测试

## 场景标签

`网络安全` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: ARES automates LLM red-teaming so you can test your models against real attacks before deployment. Plug in your atta
> L23: **What is ARES?** An orchestration framework that lets you plug in your own attacks, evaluators, and guardrails to 
> L27: * 🛡️ **For Security Teams**: Test against OWASP top-10 vulnerabilities before production

## 星数曲线

```mermaid
xychart-beta
    title "IBM/ares 星数(近 8 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-18", "2026-11-21", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 72 --> 92
    line [74, 73, 89, 90, 89, 90, 91, 91]
```

2026-11-01 74 → 2026-12-04 91（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `30dbbaf42901` · [字段定义](../../DATASET.md)*
