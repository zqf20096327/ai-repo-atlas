# Lelu-ai/lelu

⭐ 116 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Lelu-ai/lelu) · [官网](https://lelu-ai.com/) · 组织维护

**为 AI agent 的工具调用提供策略拦截、人工审批与审计**

Lelu 在 agent 执行动作前进行检查：对 shell 命令做展开解析、识别受保护文件与密钥读取、追踪会话内敏感读取后的外发数据，给出 allow/deny/human_review/compute 四种决策，并将每次决策写入可验证的哈希链审计日志。产品分两部分：面向 Claude Code/Codex 的 hook（内置规则加自定义 JSON）与面向自建 agent 和 MCP 服务器的策略引擎（支持 YAML、OPA/Rego、Cedar、CEL 条件），审批经由仪表盘、Slack、Teams 或 PagerDuty 完成。以 npm 包分发，本地运行无需账号、Docker 或配置；另提供 Lelu Cloud 托管版。文档明确说明 hook 看不到脚本文件内部、引擎自身只建议不强制执行等限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hook 可展开 shell 变量识别 rm -rf 等危险命令，并追踪会话内读密钥后的外发数据
- 引擎输出 allow/deny/human_review/compute 四种决策，审批精确绑定到单次调用
- 策略支持 YAML、OPA/Rego、Cedar 与 CEL 参数条件，含提示注入筛查与风险模型
- 审计日志带签名与哈希链，可验证、回放、导出或流至 SIEM

## 适用场景

- 阻止编码 agent 删除主目录、改写 .env 或强制推送
- agent 执行退款等敏感操作前转人工审批
- 自建 agent 按 YAML/Rego 策略管控每个 MCP 工具调用
- 为 agent 行为留存可审计证据以对接合规要求

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L6:  Lelu blocks Claude Code and Codex from deleting your home folder, and stops for you on force-pushes,
> L82: |Rules|Built in, plus your own in a JSON file|YAML, OPA/Rego, Cedar, and conditions on arguments|
> L93: It's one HTTP call from any language or framework. Lelu sits next to your policy engine and identity provider, not 

## 星数曲线

```mermaid
xychart-beta
    title "Lelu-ai/lelu 星数(近 21 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 82 --> 118
    line [85, 86, 88, 89, 90, 92, 93, 95, 97, 99, 100, 102, 101, 102, 103, 104, 105, 108, 111, 113, 115]
```

2026-11-28 85 → 2026-12-27 115（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `7cec3185c860` · [字段定义](../../DATASET.md)*
