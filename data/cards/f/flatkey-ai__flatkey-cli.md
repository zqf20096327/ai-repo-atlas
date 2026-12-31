# flatkey-ai/flatkey-cli

⭐ 783 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/flatkey-ai/flatkey-cli) · [官网](https://flatkey.ai/?utm_source=github&utm_medium=repo_homepage&utm_campaign=flatkey_cli) · 组织维护

**一个 API Key 从终端生成图片/视频/音频/文本的 CLI**

Flatkey 平台的命令行客户端，面向媒体团队与 AI agent，通过统一的 FLATKEY_API_KEY 与积分余额调用图像、视频、音频（TTS/SFX/音乐）和文本生成命令。提供 agent 友好的 --json 模式、本地输出（-o/--out）、--dry-run、模型目录发现与异步任务轮询（--wait-timeout/--poll-interval）。按账户模型目录自动路由，支持 Seedance、Wan、Kling、Grok Imagine、MiniMax 等模型族的参数校验。通过 npm 全局安装，浏览器授权登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 CLI 覆盖图像、视频、音频、文本四种生成模态
- --json 模式输出结构化结果（kind/model/state/artifacts），面向 agent 自动化
- 按账户模型目录自动路由，支持 --model 指定与 --capabilities/--pricing 查询
- 异步任务轮询与断点续传（--no-wait、--wait-timeout、--poll-interval）

## 适用场景

- 为媒体团队搭建可重复的批量生成流水线
- 让 AI agent 通过 CLI 脚本化调用媒体生成并解析 JSON 结果
- 成本敏感的多模型生成测试与迭代

## 场景标签

`图像生成` `视频生成` `语音合成` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: Creative generation from the terminal for media teams and AI agents. Generate images, videos, audio, and text throug
> L24: - One `FLATKEY_API_KEY`, one credit balance.
> L113: For live image and video generation, the CLI selects a model from your account's catalog that supports the request

## 星数曲线

```mermaid
xychart-beta
    title "flatkey-ai/flatkey-cli 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-25", "2026-12-31"]
    y-axis "stars" 775 --> 874
    line [866, 800, 799, 784, 783, 783]
```

2026-12-02 866 → 2026-12-31 783（-83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e0e35d1ab521` · [字段定义](../../DATASET.md)*
