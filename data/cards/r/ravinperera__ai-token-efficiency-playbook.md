# ravinperera/ai-token-efficiency-playbook

⭐ 22 · Python · 推送 2026-12-24 · [GitHub](https://github.com/ravinperera/ai-token-efficiency-playbook) · 个人维护

**降低 AI 编码代理 token 消耗的指令、提示与工作流手册**

一份面向 AI 编码代理的 token 节约指南仓库：提供可安装的指令适配器（AGENTS.md/CLAUDE.md/GEMINI.md 等），分别适配 Codex、Claude Code、Gemini CLI、GitHub Copilot 与 Cursor；核心内容包括上下文卫生规则、渐进式检索、模型分层路由、文档转 Markdown 工作流与 token 观测基准协议。通过 shell 安装脚本将适配器写入目标仓库，拒绝覆盖已有文件；基准为协议与夹具，README 明确声明未验证实际节省量。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 5 个工具专属指令适配器，经 install.sh 安装并默认拒绝覆盖已有文件
- 包含上下文卫生、渐进式检索、模型分层路由等规范指南
- 附带 token 效率检查脚本，可在本地或 CI 运行
- 提供基准协议、测量 CSV 模板与路由决策模板

## 适用场景

- 为团队统一配置编码代理的上下文节约规则
- 按成本与风险层级为任务选择模型档位
- 将大文档转成 Markdown 后按需检索以减少上下文
- 在 CI 中检查 AI 指令文件与日志的 token 卫生

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: Drop-in instructions, prompts, examples, and lightweight checks to reduce wasted AI tokens across Codex, Claude Code
> L46: |Tool|Installed file|
> L74: The benchmarks are protocols and fixtures, **not verified live model savings**. See `CHANGELOG.md` for changes and 

## 星数曲线

```mermaid
xychart-beta
    title "ravinperera/ai-token-efficiency-playbook 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-25", "2026-12-26"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-27 21 → 2026-12-26 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `ee75bf45bb4b` · [字段定义](../../DATASET.md)*
