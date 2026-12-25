# Celaris-dev1/Argonaut

⭐ 4 · TypeScript · 推送 2026-12-24 · [GitHub](https://github.com/Celaris-dev1/Argonaut) · [官网](https://argoai.top/argonaut) · 组织维护

**面向终端的编码 agent，主打安全研究/红队场景**

终端内运行的编码 agent：读取代码、编辑文件、运行命令并自检，默认接入无审查的开源模型，面向安全研究、红队、模糊测试等常被主流模型拒绝的任务。内置 105 个安全技能（SKILL.md 格式，自动加载），支持 /goal 持久目标、检查点回退、子 agent、headless 运行与云任务交接。免登录提供每日 token 限额的免费模型，可选登录提升限额，也可自带 Anthropic/OpenAI/Ollama 等密钥。通过脚本或二进制安装，支持 macOS/Linux/Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端编码 agent：读代码、编辑文件、运行命令并自检
- 105 个内置安全技能（侦察、SSRF、IDOR、密钥扫描等）
- 默认无审查开源模型，免登录每日 token 免费额度
- /goal 持久目标、/rewind 检查点、headless 运行、cloud handoff

## 适用场景

- 对自己的代码库做安全审计与红队测试
- 写模糊器或测试畸形输入处理
- 在脚本与 CI 中以 headless 方式修复失败测试
- 把 Claude Code / Codex 的配置导入后继续使用

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L8: Argonaut is an uncensored coding agent for your terminal, by
> L76: - **A real terminal agent** — reads the repo, edits files, runs your tests,
> L84: - **Bring your own keys too** — Anthropic, OpenAI, Google, OpenRouter, or a

## 星数曲线

```mermaid
xychart-beta
    title "Celaris-dev1/Argonaut 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-18 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `21631fba3aea` · [字段定义](../../DATASET.md)*
