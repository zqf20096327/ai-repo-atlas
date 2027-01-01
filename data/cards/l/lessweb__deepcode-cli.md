# lessweb/deepcode-cli

⭐ 2,182 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/lessweb/deepcode-cli) · [官网](https://deepcode.vegamo.cn) · 组织维护 · 中文 README

**面向开发者的 DeepSeek 专用终端 AI 编码助手**

以 npm 全局安装的终端 CLI 编码助手，为 DeepSeek 模型做专门调优：支持思考模式与推理强度控制、Agent Skills（项目/用户/全局三级扫描，兼容 .agents/skills 跨客户端互操作）、MCP 外部服务集成、/plan 规划模式、子 Agent、Git worktree 会话、图片输入、联网搜索与细粒度权限确认。配置文件与官方 VSCode 插件共享。另提供可选的 DeepCode Plus 订阅（模型套餐与图片/视频生成等增强），不订阅亦可使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 专为 DeepSeek 模型调优，支持思考模式与推理强度控制
- Agent Skills 三级作用域扫描，兼容 .agents/skills 互操作位置
- 支持 MCP 连接 GitHub、浏览器、数据库等外部服务
- 细粒度权限控制：Shell/文件/网络操作可设为允许、询问或拒绝

## 适用场景

- 在终端里用 DeepSeek 完成代码编写、重构与调试
- 通过 /plan 规划模式拆解并执行复杂编码任务
- 用 MCP 让编码助手读写 GitHub、浏览器或数据库
- 通过斜杠命令管理会话、压缩上下文与回退代码状态

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: Deep Code 是专为 `deepseek-v4` 模型优化的终端 AI 编码助手，支持深度思考、推理强度控制、Agent Skills 以及 MCP 集成。
> L41: ### **Skills**
> L136: Deep Code 支持 MCP（Model Context Protocol），可以连接 GitHub、浏览器、数据库等外部服务。在 `settings.json` 中配置 `mcpServers` 字段即可启用，启动后使用 

## 星数曲线

```mermaid
xychart-beta
    title "lessweb/deepcode-cli 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2181 --> 2191
    line [2188, 2185, 2183, 2185, 2186, 2188, 2187, 2188, 2190, 2189, 2188, 2187, 2186, 2187, 2186, 2183, 2182]
```

2026-12-02 2,188 → 2027-01-01 2,182（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a7c1683f9847` · [字段定义](../../DATASET.md)*
