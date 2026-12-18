# Green-PT/honey-for-devs

⭐ 374 · JavaScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Green-PT/honey-for-devs) · [官网](https://github.com/Green-PT/honey-for-devs) · 组织维护

**跨工具编码技能包：降低 AI 编码代理的 token 用量与 API 成本**

GreenPT 发布的编码技能（skill），安装到 Claude Code、Cursor、GitHub Copilot 等编码代理后，通过三条机制减少输出 token：YAGNI 阶梯式精简代码、去除铺垫性散文、将代理间交接压缩为紧凑 JSON/ESON 格式。内置 lite/full/ultra 强度档位与安全例外（校验、鉴权、删除等不压缩）。README 自述基准显示输出 token −40%、成本 −31%、测试 100% 通过，并注明 23 个任务为作者自写、Exercism 任务上削减幅度较小、真实会话中成本基本持平。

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

- 三条削减机制：少写代码、少写散文、压缩代理间交接格式
- lite/full/ultra 自动强度选择，不消耗推理 token
- 安全例外清单：校验、鉴权、迁移、删除等永不压缩
- honey CLI 提供代理启动、API key 管理与本地协议转换代理

## 适用场景

- 在使用 Claude Code/Cursor 等 AI 编码工具时降低 token 开销
- 多代理协作场景压缩代理间交接数据
- 用 GreenPT API key 统一运行 Claude Code 与 Codex

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: cross-tool coding skill that cuts the output tokens AI coding agents spend —
> L34: - **A skill family, not one prompt** — an always-on core plus on-demand satellites
> L83: A GreenPT coding plan gives you an API key. The `honey` CLI runs Claude Code

## 星数曲线

```mermaid
xychart-beta
    title "Green-PT/honey-for-devs 星数(近 16 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-18"]
    y-axis "stars" 358 --> 375
    line [359, 360, 361, 359, 362, 364, 367, 368, 367, 368, 369, 370, 372, 373, 374, 374]
```

2026-11-19 359 → 2026-12-18 374（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f4361b026400` · [字段定义](../../DATASET.md)*
