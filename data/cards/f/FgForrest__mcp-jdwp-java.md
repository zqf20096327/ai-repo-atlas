# FgForrest/mcp-jdwp-java

⭐ 36 · Java · MIT · 推送 2026-11-25 · [GitHub](https://github.com/FgForrest/mcp-jdwp-java) · 组织维护

**给 AI 代理提供 Java 调试器控制能力的 MCP 服务器**

基于 JDWP/JDI 的 MCP 服务器，通过 STDIO 向 Claude Code 和 Codex 暴露 50 个工具与 2 个 MCP 资源，使代理可附着运行中的 JVM：读取线程/栈帧/对象图、设置条件断点与异常断点、在挂起帧中求值 Java 表达式、修改变量值、使用 logpoints 与 watchpoints。附带 java-debug 技能。运行需 JDK 17+，源码构建需 JDK 21+，经 Maven Wrapper 编译，支持 Claude Code/Codex 插件安装或手动注册。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 JDWP 附着运行中 JVM，提供 50 个调试工具与 2 个 MCP 资源
- 支持条件断点、异常断点、延迟断点、watchpoints 与 logpoints
- 可在挂起帧中求值 Java 表达式并修改局部变量与字段
- 纯 STDIO 传输，无守护进程与额外端口

## 适用场景

- 让 AI 代理调试运行中的 Spring Boot 应用
- 排查仅特定输入触发的缺陷时设置条件断点
- 运行时修改变量做假设性验证而无需重启应用
- 追踪字段被何处代码写入

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: MCP server that gives AI agents full debugger control over running Java applications — inspect state, set breakpoint
> L11: An MCP server that speaks **JDWP** — the same protocol IntelliJ / Eclipse / VS Code use to attach — and exposes the

## 星数曲线

```mermaid
xychart-beta
    title "FgForrest/mcp-jdwp-java 星数(近 4 点)"
    x-axis ["2026-11-11", "2026-11-28", "2026-11-30", "2026-12-10"]
    y-axis "stars" 33 --> 37
    line [34, 35, 36, 36]
```

2026-11-11 34 → 2026-12-10 36（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `9600004cc110` · [字段定义](../../DATASET.md)*
