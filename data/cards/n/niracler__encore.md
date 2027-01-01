# niracler/encore

⭐ 5 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/niracler/encore) · [官网](https://encore.niracler.com) · 个人维护 · 中文 README

**回放 AI agent 会话的工具，类似 asciinema**

Encore 是一个 CLI 工具，把 Codex、Claude Code、Antigravity、WorkBuddy、Claude.ai 等 agent 的本地日志导出为可回放页面：包含对话、token/上下文柱状图、压缩记录、子代理报告、附件帧等，并生成带独立播放器的可嵌入静态目录。导出全程本地运行，自动脱敏常见密钥、邮箱与本地路径。回放目录可上传静态托管或嵌入现有网页。需要 Node.js 20.10+，通过 npx 运行；无某信号时标注为不可用而非伪造。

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

- 将 agent 日志导出为可嵌入网页的静态回放（player + session.json）
- 本地导出并自动脱敏密钥、邮箱、本地路径
- 针对各 agent 日志格式的适配器以一致性测试逐提交验证
- 上下文 token 计数含分类估算，缺失处标注 unknown 而非编造

## 适用场景

- 回放自己的 agent 编码会话，查看其工作过程与产出
- 挑选截图、裁剪对话并写介绍后分享会话
- 把回放目录托管到静态站点并嵌入网页

## 场景标签

 · 领域:开发者工具/agent 日志回放

## 证据(README 行号)

> L1: Encore · Replay an AI Agent session to see how it worked and what it delivered.
> L26: `—` means the source log format does not record that signal. Verified on every commit by `test/adapter-conformance.

## 星数曲线

```mermaid
xychart-beta
    title "niracler/encore 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-28", "2027-01-01"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-03 4 → 2027-01-01 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `8df607099f6f` · [字段定义](../../DATASET.md)*
