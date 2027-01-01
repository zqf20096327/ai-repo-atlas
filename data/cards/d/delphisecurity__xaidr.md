# delphisecurity/xaidr

⭐ 30 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/delphisecurity/xaidr) · [官网](delphisecurity.ai/xaidr) · 组织维护

**给 AI agent 提供进程内运行时安全检测库**

xaidr 是嵌入 agent 进程内部的安全传感器，在用户输入、工具调用、模型输出、A2A 协议消息四个边界扫描提示注入、越狱模式、危险工具调用、密钥泄露与协议滥用，输出 allowed/flagged/blocked/approval_required 四态裁决。核心零依赖、无网络调用、扫描延迟中位 0.43 ms，默认 monitor 模式只上报不阻断；支持 YAML 策略引擎、W3C Trace Context 委托溯源、OTel 遥测输出，并提供 LangChain/CrewAI/Haystack 集成。限制：不做跨 agent/跨会话关联，不做身份验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输入/输出/工具调用/A2A 四边界的进程内扫描与四态裁决
- 核心零必需依赖、无 API key、无网络、p95 延迟 0.57 ms
- 本地 YAML 授权策略引擎与 OTel/webhook 遥测输出
- 可选本地 ML 信号（nano）覆盖规则静默区间，默认关闭

## 适用场景

- 为自主 agent 的 shell/工具调用加运行时拦截或告警
- 按 OWASP Agentic Top 10 逐类核查 agent 安全覆盖
- 检测 agent 输出/参数中的密钥与敏感数据外泄

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L61: `xaidr` is an execution-layer sensor. It sits inside your agent process and
> L68: - In-process, per-message, per-agent runtime detection (input / output / tool /
> L91: pip install xaidr                # core, rules only: ZERO required dependencies

## 星数曲线

```mermaid
xychart-beta
    title "delphisecurity/xaidr 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-30", "2027-01-01"]
    y-axis "stars" 28 --> 31
    line [29, 30, 30]
```

2026-12-03 29 → 2027-01-01 30（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `78f5e261755e` · [字段定义](../../DATASET.md)*
