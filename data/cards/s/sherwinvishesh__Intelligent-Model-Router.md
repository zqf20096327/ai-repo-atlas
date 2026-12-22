# sherwinvishesh/Intelligent-Model-Router

⭐ 1,111 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/sherwinvishesh/Intelligent-Model-Router) · [官网](https://sherwinvishesh.github.io/Intelligent-Model-Router/) · 个人维护

**本地给提示词打分，自动路由到最便宜的可用模型以省费**

imr 是一个开源 LLM 路由工具：在本机运行的小模型（IMR-MODEL，840 MB 下载）对每条提示词给出 0-1 难度分数与 24 种任务类型，再按用户选定的 profile 把请求分发到 Haiku/Sonnet/Opus/Fable 等 Claude 模型或任何 OpenAI 风格 API 后的模型。关键机制包括任务内不换模型、prompt cache 决定何时降档、规则固定路由、shadow mode 试运行、模型不可用时自动降级。评分默认本地执行、无遥测；路由失败时请求原样放行。限制：仅支持英文，长提示词只读首尾 512 token。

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

- 本地小模型评分，0.1 秒级出分且提示词不出本机
- 24 种任务类型分类与 0-1 难度分数双信号路由
- 任务保持模型不变、按 prompt cache 收益决定降档
- 支持 pin/规则/每项目配置文件与 profile 导入分享

## 适用场景

- 用 Claude Code 编码时自动把简单请求分流到便宜模型
- 团队仓库统一配置安全类提示词始终路由到指定模型
- 在 max-savings 档位下压低每日 API 账单

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: `imr` is a free, open-source router. A small model on your computer reads each prompt you send, works
> L13: the model changes. It works with Claude Code, with tools that speak the OpenAI API, with any command
> L104: You need Python 3.11 or newer on macOS, Linux or Windows. An NVIDIA GPU or a Mac GPU makes scoring

## 星数曲线

```mermaid
xychart-beta
    title "sherwinvishesh/Intelligent-Model-Router 星数(近 10 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 135 --> 1199
    line [223, 559, 682, 813, 831, 836, 940, 1027, 1111, 1111]
```

2026-12-13 223 → 2026-12-22 1,111（+888）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `f1984ce20951` · [字段定义](../../DATASET.md)*
