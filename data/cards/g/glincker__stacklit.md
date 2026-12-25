# glincker/stacklit

⭐ 142 · HTML · MIT · 推送 2026-11-19 · [GitHub](https://github.com/glincker/stacklit) · [官网](https://stacklit.glinr.com/) · 个人维护

**为 AI 编码代理生成并维护代码库地图的 CLI 工具**

Stacklit 用 tree-sitter 解析仓库，生成包含模块、导出、依赖边与提示的 stacklit.json 索引，配合 Mermaid 图与交互式 HTML 地图；代理通过 query/slice/impact 等命令按 token 预算直接定位文件。单 Go 二进制、本地确定性运行、无 LLM 与网络调用，MIT 许可。提供 npx/brew/npm/go install 安装，stacklit setup 可配置 25 个编码助手，MCP serve 暴露 15 个工具。README 的基准测试指出对小仓库成本为负收益，定位于大仓库的定位类问题。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- tree-sitter 解析 48 种语言，其中 20 种含符号图与调用边
- query/explain/impact/path/hubs/slice 七类查询，均支持硬 --budget
- MCP 服务器 stacklit serve 提供 15 个工具，另有 minimal 配置
- git post-commit 自动刷新索引，输出确定性（同仓库同字节）

## 适用场景

- 让编码代理读取提交的索引而非反复 grep 仓库
- 大仓库中回答"某功能在哪里实现/新代码放哪里"类定位问题
- 用 check 命令在 CI 中校验架构规则
- 导出 graphml/cypher/dot/mermaid 格式的依赖图做分析

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Stacklit maps your codebase once and keeps the map fresh. It parses your repo with tree-sitter and writes `stacklit
> L15: Free and MIT, no paid tier. One Go binary, local and deterministic, no LLM, and the CLI makes no network calls. (Th
> L79: `stacklit setup` sets up 25 assistants, including Aider, Cline, Continue, OpenCode, Roo Code and Kiro, plus a gener

## 星数曲线

```mermaid
xychart-beta
    title "glincker/stacklit 星数(近 10 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-25"]
    y-axis "stars" 131 --> 143
    line [132, 133, 134, 136, 137, 138, 139, 141, 142, 142]
```

2026-11-26 132 → 2026-12-25 142（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `c765f3d7e180` · [字段定义](../../DATASET.md)*
