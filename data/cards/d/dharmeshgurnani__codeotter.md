# dharmeshgurnani/codeotter

⭐ 18 · TypeScript · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/dharmeshgurnani/codeotter) · [官网](https://codeotter.io) · 个人维护

**自托管 AI 代码审查平台：为 PR 打分并设合并门禁**

面向开发团队的自托管代码审查工具：对每个 pull request 生成 6 项 0–100 校准评分与 9 项是/否合并门禁，输出流式审查、严重度排序的发现清单与可提交的行内修复。支持纯离线运行（llama.cpp/CodeT5 sidecar）或自带各家 API key；兼容 GitHub、Bitbucket、Azure DevOps、Forgejo、Gitea 多个 Git 平台，遵循仓库的 AGENTS.md/CLAUDE.md 约定。AGPL-3.0 开源，宣称零遥测，可通过 Docker 脚本或 Node 源码部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- System 1 模型单次通过产出 6 项评分与 9 项合并门禁
- 支持 100% 离线：一键从 Hugging Face 下载 GGUF/CodeT5 模型并由 sidecar 运行
- 支持 5 种 Git 平台与 /review /describe /improve 等 PR 命令
- 提供 CLI、终端 UI 与 MCP server

## 适用场景

- 在自有服务器上对团队 PR 做自动化审查与合并把关
- 内网/离线环境下用本地模型审查代码
- 替代按席位收费的托管审查服务以控制成本

## 场景标签

`代码审查` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L5: ### Self-hosted AI code review that scores every pull request.
> L77: A System 1 model answers 6 scored rubrics and 9 yes/no merge gates in one pass. Typed answers, not numbers guessed 
> L85: Download open-weight GGUF and CodeT5 models from Hugging Face in one click. CodeOtter runs the sidecars and picks u

## 星数曲线

```mermaid
xychart-beta
    title "dharmeshgurnani/codeotter 星数(近 10 点)"
    x-axis ["2026-11-10", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-13", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 19
    line [3, 10, 11, 13, 14, 15, 16, 17, 18, 18]
```

2026-11-10 3 → 2026-12-25 18（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `86bbaed20055` · [字段定义](../../DATASET.md)*
