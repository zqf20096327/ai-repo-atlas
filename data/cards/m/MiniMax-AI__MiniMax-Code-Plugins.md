# MiniMax-AI/MiniMax-Code-Plugins

⭐ 36 · JavaScript · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/MiniMax-AI/MiniMax-Code-Plugins) · 组织维护 · 中文 README

**MiniMax Code 社区插件注册表与贡献工具链**

MiniMax Code 的社区插件仓库：插件以 `plugins/<owner>/<name>` 单目录形式提交，一个 pull request 即完成发布，CI 在合并前校验用户实际安装的包。插件形态包括 Skills（可复用指令与工作流）、MCP server（stdio/streamable-http/sse 连接本地与远程工具）和仅限 MiniMax Code Desktop 的 Extension。要求 Node.js >= 22.18.0，通过 npm 脚本生成脚手架并执行检查。贡献条款限制提交内容不含密钥、原生二进制与隐藏遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单目录单 PR 的插件发布流程，源码、文档与评审同仓
- 支持 Skills、MCP server（stdio/streamable-http/sse）与 Desktop Extension 三种插件形态
- npm run create 脚手架与 npm run check CI 校验
- 禁止提交密钥、原生二进制、符号链接与隐藏遥测

## 适用场景

- 为 MiniMax Code 打包并发布可复用的 Skill 插件
- 通过 MCP server 让 MiniMax Code 接入本地工具或远程服务
- 为 MiniMax Code Desktop 开发扩展模块

## 场景标签

 · 领域:AI 编码工具生态/插件分发

## 证据(README 行号)

> L15: MiniMax Code Plugins is the community home for Agent Plugins that run in MiniMax Code. Put a
> L64: Connect MiniMax Code to local tools or remote services with `stdio`, `streamable-http`, or `sse`.
> L80: A Plugin Extension runs only in MiniMax Code Desktop. Scaffold one with the following command.

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/MiniMax-Code-Plugins 星数(近 10 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-19", "2026-12-21"]
    y-axis "stars" 25 --> 37
    line [26, 27, 28, 29, 30, 31, 34, 35, 36, 36]
```

2026-11-22 26 → 2026-12-21 36（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b77c0f6359a9` · [字段定义](../../DATASET.md)*
