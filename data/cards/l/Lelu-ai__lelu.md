# Lelu-ai/lelu

⭐ 119 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Lelu-ai/lelu) · [官网](https://lelu-ai.com/) · 组织维护

**给 AI agent 的 MCP 工具调用加策略、人工审批与审计的开源防护层**

由 hook 与 engine 两部分组成：hook 通过 setup 命令接入 Claude Code 与 Codex CLI，拦截 shell 命令、文件路径与网络请求（如展开变量识别 rm -rf、拒绝 force-push、敏感读取后出站转人工）；engine 以 HTTP 接口对自建 agent 的任意动作做授权判定，返回 allow/deny/human_review/compute 四种决定，支持 YAML、OPA/Rego、Cedar 策略与签名哈希链审计日志。默认以 shadow 模式启动只记录不拦截。MIT 开源、本机运行，另有托管云版本。hook 无法看到脚本内部，定位为安全网而非沙箱。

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

- hook 拦截 Claude Code/Codex 的危险命令并给出原因说明
- engine 提供 allow/deny/human_review/compute 四种决策接口
- 支持 YAML、OPA/Rego、Cedar 策略与可验证、可重放的哈希链审计日志
- 人工审批绑定单次精确调用，支持 Slack/Teams/PagerDuty 与多审批人仲裁

## 适用场景

- 防止编码 agent 删除家目录或强推分支
- agent 读取密钥后对外发送数据时转人工审批
- 为自建 agent 的敏感操作接入策略引擎与审计日志

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L8:  Lelu blocks Claude Code and Codex from deleting your home folder or force-pushing, and stops for you on
> L91: |For|Your own Claude Code or Codex|Agents you build, and MCP servers you want to guard|
> L94: |Rules|Built in, plus your own in a JSON file|YAML, OPA/Rego, Cedar, and conditions on arguments|

## 星数曲线

```mermaid
xychart-beta
    title "Lelu-ai/lelu 星数(近 22 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 88 --> 121
    line [90, 92, 93, 95, 97, 99, 100, 102, 101, 102, 103, 104, 105, 108, 111, 113, 115, 116, 117, 118, 119, 119]
```

2026-12-04 90 → 2027-01-02 119（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `0607391da6cf` · [字段定义](../../DATASET.md)*
