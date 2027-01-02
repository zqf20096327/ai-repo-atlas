# aijacob/forgetmeknot

⭐ 4 · JavaScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/aijacob/forgetmeknot) · 个人维护

**给 AI agent 的本地加密长期记忆：不出机器、不设服务器**

一个以 npm 全局安装的本地 agent 记忆工具：用 knot init 从项目文档、代码与 git 历史学习，把决策与约定存为带来源、日期的加密条目（AES-256-GCM），检索时词法、语义、名称与日期并用，再由一个 22.7M 参数的注意力网络在 CPU 上离线重排。通过 MCP stdio 接入 25 种已知的编码 agent，插件模式可按文件打开或命令失败时主动投递笔记。来源分四级决定权限，指令样文本进入隔离区。明确说明尚未经外部安全审计，单库超 5 万条记忆时建议换用其他方案。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记忆按来源（用户/agent/文件/网页）分级决定展示与修改权限
- 45 类密钥与个人数据在保存前移除，指令样文本进入隔离区
- 本地 CPU 离线检索，无需模型即可工作，可选接入 ollama 等 27 个后端
- knot verify 检测数据篡改，删除会同步清除信念、历史与会话

## 适用场景

- 让编码 agent 在会话结束后记住项目决策与约定，下次会话取回
- 防备通过网页注入污染 agent 记忆的提示词攻击
- 在离线或隐私要求下保存可搜索、可回放的历史会话
- 把 ChatGPT/Claude 导出等旧记忆迁入本地管理

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: Your coding agent forgets everything when the session ends. forgetmeknot keeps the decisions, conventions and fixes,
> L21: 25 agents are known: Amp, Antigravity, Claude Desktop, Cline, Cline CLI, Codex, Copilot in VS Code, Copilot CLI, Cr

## 星数曲线

```mermaid
xychart-beta
    title "aijacob/forgetmeknot 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-31 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5f9fd1dc9d2d` · [字段定义](../../DATASET.md)*
