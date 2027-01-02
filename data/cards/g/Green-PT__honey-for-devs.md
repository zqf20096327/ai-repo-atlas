# Green-PT/honey-for-devs

⭐ 372 · JavaScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Green-PT/honey-for-devs) · [官网](https://github.com/Green-PT/honey-for-devs) · 组织维护

**降低 AI 编码代理 token 消耗与 API 成本的跨工具技能**

GreenPT 出品的三合一工具：一个编码技能让代理写更少代码与文字；一个输出压缩器在模型读取前缩短命令输出，可接入 Claude Code、Codex 与 OpenCode；一个 CLI（honey doctor/usage）分析每次请求的组成与成本。README 附带基准数据（26 模型、Opus 5.5 等），并声明质量与不使用技能时持平。安装方式为 Claude Code 插件市场或 npm 全局安装，MIT 许可。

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

- 技能 + 输出压缩器 + CLI 三部分，各自附基准数据
- 支持 Claude Code、Cursor、Codex、GitHub Copilot 等 20+ 客户端
- honey launch 通过本地代理让 Claude Code/Codex 运行 GreenPT 模型
- 安全豁免：输入校验、错误处理、鉴权等不被压缩

## 适用场景

- 降低日常 AI 编码会话的 API 账单
- 分析 Claude Code 会话中每次请求的 token 构成
- 压缩 agent 之间的交接数据以减少 token

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L6: cuts the tokens AI coding agents spend, without losing correctness. Three parts, each
> L17: The skill works with **Claude (claude.ai and the API), Claude Code, Cursor, GitHub Copilot,
> L154: npm install -g github:Green-PT/honey-for-devs

## 星数曲线

```mermaid
xychart-beta
    title "Green-PT/honey-for-devs 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-21", "2026-12-23", "2027-01-02"]
    y-axis "stars" 367 --> 375
    line [368, 369, 370, 372, 373, 374, 373, 374, 374]
```

2026-12-04 368 → 2027-01-02 374（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `539b9d714a32` · [字段定义](../../DATASET.md)*
