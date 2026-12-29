# akasecurity/ai-tc

⭐ 17 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/akasecurity/ai-tc) · [官网](https://akasecurity.github.io) · 组织维护

**本地扫描 Agent 提示与工具调用的策略守卫插件**

AI Traffic Control 是部署在 agent 会话中的策略引擎：提示词、工具调用、响应与文件读取在生效前经过单一控制点，按本地规则包（regex/关键词/校验器）检测密钥、PCI、PHI/PII 与危险命令，产出 monitor/warn/redact/block/exception 五种处置。检测与日志全部留在本地 SQLite（~/.aka/data/aka.db），以 Claude Code/Claude Desktop 插件与独立 aka CLI 形式分发；可通过 aka attach 将事件转发到组织自建的控制面。限制：默认安装无 redact/block 规则，存储内容默认不脱敏；VS Code 与 Cursor 集成尚未经端到端验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类策略处置：monitor、warn、redact、block、exception
- 检测含 AWS 密钥形态、Luhn 校验卡号、ICD-10/SSN 等，含熵值校验降低误报
- 全部检测与日志留在本地 SQLite，检测路径不向模型或第三方发送数据
- 通过 aka attach 接入组织自建控制面，支持 --scoped 只上报已登记仓库

## 适用场景

- 防止 agent 会话把密钥、客户 PII 发给模型
- 拦截 curl 管道执行、rm -rf、强推等危险命令
- 企业集中审计员工 agent 会话的活动记录

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10:  Every event in an agent session runs through one control point before it takes effect.
> L12:  Prompts, tool calls, responses and file reads, scanned against your rule packs on your machine. Open source, by AK
> L60: `ai-tc` installs as a plugin through the AKA marketplace. The `aka` CLI installs on its own, with or without a codi

## 星数曲线

```mermaid
xychart-beta
    title "akasecurity/ai-tc 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-30 17 → 2026-12-29 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `2c350a18efeb` · [字段定义](../../DATASET.md)*
