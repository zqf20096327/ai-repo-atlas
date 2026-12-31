# systemind-team/deep-bug-swarm

⭐ 3 · TypeScript · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/systemind-team/deep-bug-swarm) · [官网](https://www.sharednet.ai/code-review) · 组织维护

**多智能体群组代码审查工具：全仓扫描并以失败测试证实隐藏 bug**

Deep Bug Swarm 是运行在 SharedNet Swarm 上的多智能体代码审查产品：克隆仓库后按约 3,000 行切分区域，由最多 1,024 个 agent 认领阅读并提交可疑点，红队 agent 为每个可疑点编写并运行测试，仅保留测试真实失败的项；每条发现附 reach 路径、早期 issue/PR 链接，可一键生成最小补丁与 PR。提供网站、Swarm API、MCP 接入 coding agent、本地脚本与自托管站点五种使用方式。非商业用途采用 PolyForm 许可，商业使用需另行授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个 bug 由真实运行且失败的测试证实，未证实项列入 report.md 待定区
- 16/64/128/1,024 四档 agent 规模对应不同仓库体量
- 发现带 reach 路径与早期报告链接，修复保留失败测试作回归测试
- 提供 Swarm API、MCP 服务器、本地 Docker agent 运行与自托管站点

## 适用场景

- 对整个仓库或 monorepo 做隐藏 bug 的全面审查
- 把经测试证实的 bug 修复以 PR 形式提交给上游开源项目
- 通过 MCP 让自己的 coding agent 在任务较宽时发起 swarm 审查
- 在本地机器用自有 Codex/Claude Code 账号运行审查

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L9:  A swarm of agents hunting for the worst hidden bugs.
> L23: Deep Bug Swarm runs on SharedNet Swarm, where many agents share one Room and divide the work as they go. This repos
> L78:  How a review works. 1, read all of it: clone the repository at one commit; areas.md cuts the source into areas of 

## 星数曲线

```mermaid
xychart-beta
    title "systemind-team/deep-bug-swarm 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `75c179e936c4` · [字段定义](../../DATASET.md)*
