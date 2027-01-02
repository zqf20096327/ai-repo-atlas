# jakcmencz/sentinel-ir-mcp

⭐ 29 · JavaScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/jakcmencz/sentinel-ir-mcp) · [官网](https://www.npmjs.com/package/sentinel-ir-mcp) · 个人维护

**给 AI 编码代理提供 JS/TS/Python/Rust 文件结构化 IR 的 MCP 服务器**

面向 Claude Desktop、Cursor、Windsurf 等 MCP 客户端的只读 stdio 服务器：代理以紧凑的结构化中间表示替代原始源码读取文件，输出风险等级、危险能力（eval、child_process）、路由、导入导出、网络/文件系统/进程/加密调用等事实，几百字符内概括一个文件，支持单文件与目录批量分析并按风险排序。附带 setup/doctor/guide 命令自动写入客户端配置并做真实 MCP 握手自检。只读、沙箱化、用户级排除清单、可选审计日志；需 Node.js 20+，无编译步骤（解析器为 WebAssembly）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个 analyze 工具输出紧凑 IR：风险等级、forbidden 事实、sha256、目录风险统计
- 支持脚本、构建文件与 CI 流水线的文本模式检查（识别 reverse_shell、凭据外泄等模式）
- setup 命令确认后写入 Cursor/Windsurf/Claude Desktop 配置，doctor 做真实 MCP 握手验证
- 只读沙箱设计：用户级排除、拒绝主目录/整盘、可选审计日志

## 适用场景

- 让代理先做目录级风险分诊，再只精读重点文件
- 安装或运行 npm/PyPI/crates 包前让代理审查其代码
- 为 AGENTS.md 或客户端规则生成工作流指引文本

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: MCP server for `sentinel-ir`:
> L12: compact **structural IR** of JavaScript, TypeScript, Python and Rust files instead of the raw source.
> L103: Requires Node.js 20 or newer. `npx` downloads and runs the server; there is

## 星数曲线

```mermaid
xychart-beta
    title "jakcmencz/sentinel-ir-mcp 星数(近 8 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 16 --> 30
    line [17, 21, 22, 25, 26, 27, 29, 29]
```

2026-12-23 17 → 2027-01-02 29（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `01b808aebd2d` · [字段定义](../../DATASET.md)*
