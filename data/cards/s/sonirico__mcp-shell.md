# sonirico/mcp-shell

⭐ 116 · Go · GPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/sonirico/mcp-shell) · [官网](https://sonirico.dev/posts/the-allowlist-that-runs-anything/) · 个人维护

**给 LLM 提供受控 shell 执行能力的 MCP 服务器**

Go 编写的 MCP 服务器，把文件读取/搜索、git 检查与（可选的）写入、脚本执行注册为 MCP 工具，供 Claude Desktop 等 MCP 客户端中的 LLM 调用。默认安全模式：路径限制在 working_directory、写操作需显式开启、无网络类 git 命令；安全策略可用 YAML 定制；完整无限制的 shell_exec 需 MCP_SHELL_ALLOW_UNSAFE=1 显式开启。提供 Docker 镜像与源码构建两种运行方式，git 工具要求 git 2.38+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 默认安全模式仅注册类型化工具，不提供原始 shell
- 路径约束于 working_directory，git 参数经位置传递与校验加固
- 写文件/git 写操作与脚本执行默认关闭、需 opt-in
- 支持 Docker（非 root Alpine 镜像）与源码安装

## 适用场景

- 让 Claude Desktop 里的 LLM 安全读取和检索本地代码库
- 以可控方式让 AI 助手执行 git 检查与提交
- 本地开发中需要时开启 shell_exec 供模型执行命令

## 场景标签

 · 领域:LLM 基础设施/MCP 工具

## 证据(README 行号)

> L6: MCP server that runs shell commands. Your LLM gets a tool; you get control over what runs and how.
> L8: Built on mark3labs/mcp-go. Written in Go.
> L76: Secure mode (the default) registers these typed tools. `*` marks a required

## 星数曲线

```mermaid
xychart-beta
    title "sonirico/mcp-shell 星数(近 4 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-24", "2026-12-30"]
    y-axis "stars" 113 --> 117
    line [114, 115, 116, 116]
```

2026-12-01 114 → 2026-12-30 116（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `15f4e85937e8` · [字段定义](../../DATASET.md)*
