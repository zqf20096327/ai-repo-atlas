# galfrevn/typ0

⭐ 82 · C · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/galfrevn/typ0) · [官网](https://typ0.sh) · 个人维护

**终端里的轻量开源编码 agent：探索代码、并行试修、审查提交**

以单个可执行文件分发的终端编码 agent（约 0.3 MB），提供代码探索、并行修复对比（race，多份项目副本中各自尝试直到测试通过）、agent 交叉 review、变更后自动运行测试命令并修复（最多三次）、后台执行慢命令、语言服务器类型检查、/diff 查看与撤销/重做、权限规则与沙箱检查、成本限额等机制。支持 ACP 客户端、GitHub Actions、AGENTS.md 项目规则、MCP 服务器接入，可通过 ChatGPT 订阅登录或连接 Ollama/LM Studio 本地模型。官方标注为实验性，建议配合版本控制使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- race 并行修复：多个 agent 在独立项目副本中尝试，提交首个通过测试的补丁
- /check 自动运行测试命令并由 agent 修复失败项
- 支持 Ollama/LM Studio 本地模型与 ChatGPT 订阅浏览器登录
- 提供 /diff 撤销重做、/rules 权限规则、/cost 成本限额

## 适用场景

- 在终端中探索和修改代码库并提交修复
- 对未暂存的 diff 或变更做 AI 审查
- 自动生成 commit message 与 GitHub PR

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  A lightweight, open-source coding agent for your terminal.
> L55: - **Compare fixes.** Give `race` a failing test. Agents work in separate copies of your project so you can review t
> L48: Use `/connect` to switch providers or run a local model with Ollama or LM Studio. With a ChatGPT subscription, run 

## 星数曲线

```mermaid
xychart-beta
    title "galfrevn/typ0 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 44 --> 77
    line [46, 51, 54, 63, 72, 75, 75]
```

2026-12-26 46 → 2027-01-02 75（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e189984a7c83` · [字段定义](../../DATASET.md)*
