# sakuga-software/kento

⭐ 3 · TypeScript · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/sakuga-software/kento) · [官网](https://kento-review.com) · 组织维护

**以 GitHub App 形式对 PR 做 AI 代码审查的服务，可自托管**

Kentō 是一个面向 GitHub pull request 的 AI 代码审查系统，以 GitHub App、Web 服务与自托管 runner 三种形态运行：服务通过 webhook 接收事件并在 Postgres 排队，runner 克隆 PR、构建上下文包并调用模型生成审查发现。审查按 lite/balanced/heavy 三级模型执行，PR 描述末尾写入 1-5 分评分块，按 P0/P1/P2/security 优先级给出发现与行内评论；后续 push 会检查修复并解决线程，被 reject 的发现不再重复出现。模型提供方可自选（Anthropic、OpenRouter、OpenAI 兼容服务器或本地 Ollama），成本按次计费并设月度上限。限制：不审查 fork PR 与 draft，模型不执行 PR 代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 push 到 merge 追踪每个发现，被拒绝的发现保持拒绝状态
- 三级审查模型（lite/balanced/heavy），管理员可按组织/仓库更换提供方与模型
- 预置 12 个模型提供方（含本地 Ollama），全部走 OpenAI 兼容 API
- @kento-review 评论命令：review/resolve/reject，带成本上限与仪表盘

## 适用场景

- 在自己服务器上自托管 AI 代码审查，代码与模型密钥不出内网
- 让审查线程跟随修复自动解决与关闭
- 按仓库控制每月审查成本上限并查看各次审查费用

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7:  AI code review for GitHub pull requests, on your own servers, with your own model key. It follows each finding from
> L26:  The diff goes to the model provider you choose: Anthropic, OpenRouter, any server with the OpenAI
> L83: 3. The runner clones the pull request without a checkout, builds the pack, calls the model, and

## 星数曲线

```mermaid
xychart-beta
    title "sakuga-software/kento 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `92fcfea0a106` · [字段定义](../../DATASET.md)*
