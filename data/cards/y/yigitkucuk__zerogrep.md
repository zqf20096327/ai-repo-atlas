# yigitkucuk/zerogrep

⭐ 72 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/yigitkucuk/zerogrep) · [官网](https://yigitkucuk.com/zerogrep/) · 个人维护

**为编码 agent 提供仓库级上下文检索与代码审查的 MCP 服务器**

ZeroGrep 以 MCP 服务器形式运行，将仓库、兄弟依赖与 git 历史打包为 SubQ Savant 前缀（最高 3.35M tokens），以不可变 diff 尾部追加工作区修改以保持缓存命中，并通过磁盘校验每条 file:line 引用。提供 16 个 MCP 工具，覆盖 PR 审查、漏洞审计、代码定位、函数级规则扫描等。需要 SubQ API key；README 自述在多个基准上的结果，并注明判分方式、超时与短查询场景下不如原生 Read/Grep 等限制。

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

- 16 个 MCP 工具（stdio），覆盖审查、审计、定位、sweep 等任务
- 每次返回前对文件路径、行区间与符号做磁盘校验（Gate 1/2）
- 支持 Claude Code、Codex、Pi、Cursor、OpenCode 及本地 CLI 接入
- 自述缓存命中 99.99% 的前缀 + diff 尾部机制

## 适用场景

- 让编码 agent 获得整仓库上下文以定位与修改代码
- 对 PR 做多轮审查并验证引用出处
- 对整仓库做漏洞审计与函数级规则扫描

## 场景标签

`代码审查` `编码 Agent` `RAG` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L17: **ZeroGrep** is open-source Repo RAM for coding agents. It packs a repository, its sibling dependencies, and its gi
> L148: ZeroGrep exposes **16 MCP tools** over stdio plus two resources (`zerogrep://status`, `zerogrep://manifest`).

## 星数曲线

```mermaid
xychart-beta
    title "yigitkucuk/zerogrep 星数(近 5 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-30", "2027-01-02"]
    y-axis "stars" 56 --> 73
    line [57, 62, 71, 72, 72]
```

2026-12-20 57 → 2027-01-02 72（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `903269a7059b` · [字段定义](../../DATASET.md)*
