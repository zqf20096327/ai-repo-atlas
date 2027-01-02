# ralis-ai/weir

⭐ 17 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/ralis-ai/weir) · 组织维护

**检测 AI agent 与 Claude Code 会话是否泄露 API 密钥的安全工具**

Weir 通过投放假密钥（canary token）测试自建 agent：在真实密钥所在位置放置唯一假值，让 agent 遥测流向本地假模型，再检索所有 span、日志、指标中的精确值，输出 leak/clean/incomplete 判定。另一模式监控本机 Claude Code 会话，状态栏统计真实密钥进入上下文或经工具调用外发的情况，可选 redaction hook 在模型读取前替换已知密钥。离线确定性判定，无 AI 参与决策，不外发数据。提供 pytest fixture、CI Action 与 Agent Skills 格式的引导技能。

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

- 假密钥投放 + 精确值匹配判定，命中即为真实泄露
- 覆盖 span、日志、指标、控制台、发往模型的 prompt 及其他服务请求
- Linux 下可用非特权用户命名空间实现无外网隔离运行
- Claude Code 状态栏与 redaction hook，密钥仅以指纹存储

## 适用场景

- 在 CI 中检测 agent 框架是否把密钥复制进 trace 与日志
- 监控本机 Claude Code 会话中真实密钥的进出情况
- 部署前验证凭证替换或沙箱是否真正拦截外发

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: **Catch your AI agent leaking API keys.** Agent frameworks can copy keys into traces and logs, and coding agents can
> L25: `weir-run` plants a unique fake key wherever a real one would live, runs your agent's own flows against a local fak

## 星数曲线

```mermaid
xychart-beta
    title "ralis-ai/weir 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-21", "2027-01-02"]
    y-axis "stars" 16 --> 19
    line [18, 17, 17]
```

2026-12-04 18 → 2027-01-02 17（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4d348945f71c` · [字段定义](../../DATASET.md)*
