# TaugXn/CommandLens

⭐ 3 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/TaugXn/CommandLens) · 个人维护 · 中文 README

**为开发者解释 AI Agent 所执行命令的本地词典工具**

以 Hook/MCP/插件形式接入 Codex、Claude Code、DSH 与 HanaAgent 四个宿主，拦截其终端命令与文件操作，用本地词典（builtin.md + 可自定义的 custom.md）在本机生成中文说明并展示执行状态（已提交/运行中/成功/失败/已拒绝等）。解释不调用模型；记录保留 7 天、最多 400 条；提供浏览器面板查看会话，本地链接含访问密钥。仅支持 Windows，需 Node.js 24+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地词典生成中文命令说明，解释在本机完成、无需调用模型
- 通过 Hook、STDIO MCP、插件、应用市场四种方式分别接入四个宿主
- 自定义词典可整条覆盖默认规则，按子命令具体程度决定优先级
- 每 7 天自动检查更新，更新请求不上传命令与输出

## 适用场景

- 查看 Codex/Claude Code 会话中 Agent 具体执行了哪些命令和结果
- 把团队常用命令的解释规则写进自定义词典长期使用
- 在 DSH 或 HanaAgent 侧栏浏览命令执行记录

## 场景标签

 · 领域:开发者工具/AI Agent 可观测

## 证据(README 行号)

> L5: 命令透镜用本地词典解释终端命令和文件操作，显示操作对象和执行结果。支持 Codex、Claude Code、DeepSeek Harness（DSH）和 HanaAgent。
> L47: 命令解释在本机完成，无需调用模型。每 7 天自动向 GitHub 检查一次更新，也可随时手动检查。确认后下载并校验安装包。更新请求不上传命令、输出或词典。

## 星数曲线

```mermaid
xychart-beta
    title "TaugXn/CommandLens 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `28532e37c610` · [字段定义](../../DATASET.md)*
