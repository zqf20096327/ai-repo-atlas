# bgauryy/octocode

⭐ 990 · Rust · MIT · 推送 2026-12-28 · [GitHub](https://github.com/bgauryy/octocode) · [官网](https://octocode.ai/) · 组织维护

**为 AI agent 提供跨本地代码与 GitHub 的代码检索与溯源工具集**

Octocode 以 MCP 服务器和 CLI 双形态提供 16 个工具：本地代码检索与读取（structureSearch/localSearch/localFetch）、LSP 符号追踪（lspSearch）、GitHub 仓库/代码/历史查询（gh* 系列）、包元数据解析（artifactSearch）、依赖图分析（graph*）、漏洞通告核对（securityCheck）与语义分类（clasify，需 provider key）。README 附带自身对比基准数据与使用示例。GitHub 工具只读，写操作需另用 GitHub CLI；无 token 时限公共仓库且代码搜索不可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一套工具经 MCP 接入编码 agent 或在终端以 CLI 运行
- 16 个工具覆盖本地/远端代码检索、符号追踪、提交溯源、依赖图与漏洞核对
- 提供 20+ 个捆绑 skill，覆盖研究、调试、评审、编排等工作流
- Rust 二进制可脱离 Node 独立运行，预编译覆盖 macOS/Linux/Windows

## 适用场景

- 让编码 agent 追踪函数调用者并引用到具体行号
- 定位引入某行为的提交、PR 或补丁
- 核对漏洞通告是否影响 lockfile 中的版本
- 分析依赖影响面：导入者、循环依赖与变更波及文件

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L11: Octocode helps you answer questions about code and show where the answer came from. Trace a caller to its source li
> L41: ### Connect your agent over MCP
> L73: **16 tools.** With default settings you get 7 tools over MCP and 13 in the CLI. Set `OCTOCODE_ENABLE_LOCAL=true` in

## 星数曲线

```mermaid
xychart-beta
    title "bgauryy/octocode 星数(近 16 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-27", "2026-12-30"]
    y-axis "stars" 967 --> 992
    line [969, 971, 972, 973, 976, 977, 979, 981, 982, 984, 985, 986, 987, 986, 987, 990]
```

2026-12-01 969 → 2026-12-30 990（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6b3a9367ef18` · [字段定义](../../DATASET.md)*
