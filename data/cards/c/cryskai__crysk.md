# cryskai/crysk

⭐ 24 · TypeScript · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/cryskai/crysk) · [官网](https://crysk.dev) · 组织维护

**多智能体 PR 代码审查引擎，基于 Claude Code CLI 运行**

以 CLI、GitHub Action 与托管 GitHub App 三种形态提供的 PR 审查引擎：hunter agent 逐块扫描仓库与 diff，去重合并草稿，对抗性 refuter 质询严重发现的证据，分层（blocking/advisory）由确定性代码而非模型分配。自身不调用模型 API，而是派生 Claude Code CLI 子进程并继承其认证，因此运行必需已认证的 claude、git 与 gh。定位为高精度、窄覆盖，只报逻辑、状态与信任边界类缺陷，不涉及风格；本地为助手角色，CI 中 commit status 默认作合并门禁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体流水线：hunter 扫描、去重合并、对抗性 refuter 质询、确定性分层
- 自身不调用模型 API，派生 Claude Code CLI 并继承其认证
- 本地报告不阻断合并，CI 中 blocking 发现默认作为门禁，advisory 模式保持绿色
- 隔离模型：审查 agent 只读工具面，driver 独占文件写入与 gh/git I/O

## 适用场景

- 在每次 pull request 上运行一致的自动化代码审查
- 检测竞态、吞错、陈旧派生状态与缺失权限检查等缺陷
- 让 AI 编码 agent 按 llms.txt 文档安装并驱动仓库审查

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5: A multi-agent PR-review engine. A hunter agent sweeps every hunk of a repo checkout and its diff, a
> L51: Crysk does not call any model API of its own. It **spawns the Claude Code CLI as a subprocess** and
> L56: |**Claude Code CLI**, installed *and authenticated*|everything|nothing runs — it is the engine|

## 星数曲线

```mermaid
xychart-beta
    title "cryskai/crysk 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-12-04", "2026-12-05", "2026-12-23"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-11-24 21 → 2026-12-23 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c0e21727e5f9` · [字段定义](../../DATASET.md)*
