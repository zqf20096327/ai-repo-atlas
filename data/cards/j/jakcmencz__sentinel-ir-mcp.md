# jakcmencz/sentinel-ir-mcp

⭐ 25 · JavaScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/jakcmencz/sentinel-ir-mcp) · [官网](https://www.npmjs.com/package/sentinel-ir-mcp) · 个人维护

**供 AI 编程助手读取代码结构摘要的 MCP 服务器**

面向 MCP 客户端的 stdio 服务器，包装 sentinel-ir 库：为 JavaScript、TypeScript、Python、Rust 文件生成紧凑的结构化中间表示（风险级别、eval/child_process 等危险能力、路由、导入导出、网络/文件系统/进程/加密调用），供 Claude Desktop、Cursor、Windsurf 等 AI 代理在读取原始源码前先做文件分诊。只读、沙箱执行、用户级排除列表、可选审计日志。提供 analyze_code/file/directory 三个工具，npx 运行无需编译（解析器为 WebAssembly），setup 命令可写入各客户端配置。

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

- analyze_directory 按风险排序输出目录摘要并给出风险计数
- 支持 JS/TS/Python/Rust 完整 IR，脚本与构建文件返回文本模式检测
- setup 命令自动写入 Cursor/Windsurf/Claude Desktop 等客户端配置并先确认
- 只读沙箱设计，工具标注 readOnlyHint，可选审计日志

## 适用场景

- 让 AI 代理在安装或运行第三方包前先检查文件风险
- 大型项目中让代理先分诊再读取关键源码文件
- 为代理生成 AGENTS.md 规则文本（guide 命令）

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: MCP server for `sentinel-ir`:
> L11: Model Context Protocol client read a
> L12: compact **structural IR** of JavaScript, TypeScript, Python and Rust files instead of the raw source.

## 星数曲线

```mermaid
xychart-beta
    title "jakcmencz/sentinel-ir-mcp 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 16 --> 26
    line [17, 21, 22, 25]
```

2026-12-23 17 → 2026-12-26 25（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `a1bb598bb7f8` · [字段定义](../../DATASET.md)*
