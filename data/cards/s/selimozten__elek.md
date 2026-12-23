# selimozten/elek

⭐ 19 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/selimozten/elek) · [官网](https://elek.sh) · 个人维护

**只读 AI 代码审查 GitHub Action：交叉审查 PR 但不能批准合并**

自托管的 GitHub Action，在 PR 打开、更新、重开或标记 ready 时对 diff 运行一次模型会话，发布总结评论与行内评论。安全模型限定模型只获得 read/grep/find/ls 工具，无 shell、无文件写入、无 MCP，模型不接触 GITHUB_TOKEN，Action 本身无批准/合并/关闭代码路径，发布前脱敏 token 形状的密钥。策略仅从 base 分支的 .elek.yml 读取，支持自定义 provider、模型、严重度阈值与指导文件。不支持 fork PR。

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

- 只读安全模型：无 shell/写文件/MCP，模型不接触 GITHUB_TOKEN
- 无批准、合并、关闭代码路径，仅以 COMMENT 事件发布评论
- 策略与指导文件只从 base 分支读取，PR 无法更改审查自己的规则
- 输出 token 用量与成本估算

## 适用场景

- 在 CI 中对每个 PR 自动运行模型代码审查
- 限制 AI 审查权限、防止其改动仓库
- 按仓库自定义审查规则与严重度阈值

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  Read-only AI code review for pull requests.
> L116: elek works with any provider Pi supports. Set `provider`, `model`, and the

## 星数曲线

```mermaid
xychart-beta
    title "selimozten/elek 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-24 19 → 2026-12-23 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `74c21627386f` · [字段定义](../../DATASET.md)*
