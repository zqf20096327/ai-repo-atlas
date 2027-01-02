# monabji/blood-transfusion

⭐ 29 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/monabji/blood-transfusion) · [官网](https://monabji.github.io/blood-transfusion/) · 个人维护

**本地代理：为编码 agent 裁剪冗余上下文以降低 token 费用**

运行于本机的代理程序，在编码 agent（Claude Code、Codex、OpenCode、Gemini）的消息发出前剔除重复文件读取、冗长测试日志等冗余内容，并保持每次工具输出一致以维持 prompt cache 生效。用 Blood 语言编写，Linux x86_64 下约 9.3 MB；提供 CLI 命令（audit/run）与终端界面，可在界面中连接 agent、开关过滤并查看节省金额，开/关切换基于 systemd/launchd。README 自述 Blood v0.0.24 为 pre-alpha，TLS 与密码学未经独立安全审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 本地代理监听 127.0.0.1:7777，过滤后再发出请求
- 工具输出只清洗一次并复用相同副本以保持 prompt cache
- 提供 audit/run CLI、终端界面与按请求的成本/剔除内容统计
- 支持安装包下载并校验 SHA-256，另提供 npx 与 Homebrew 安装

## 适用场景

- 降低编码 agent 会话的 token 开销
- 离线审计过往 API 用量
- 查看每次请求的明细与节省情况

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L14: Blood Transfusion runs on your computer and strips that clutter before the message leaves. It keeps your prompt cac
> L33: transfusion run -- claude   # Proxy one Claude Code session

## 星数曲线

```mermaid
xychart-beta
    title "monabji/blood-transfusion 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 27
    line [5, 25, 25]
```

2026-12-31 5 → 2027-01-02 25（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f1a18197feb8` · [字段定义](../../DATASET.md)*
