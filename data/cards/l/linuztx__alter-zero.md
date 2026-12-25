# linuztx/alter-zero

⭐ 212 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/linuztx/alter-zero) · 个人维护

**终端里的开源 AI 编码代理：读写代码、调试、执行命令**

用 Rust 编写的终端编码代理，工作在用户项目目录中：读取文件、编辑代码、运行命令并检查结果，另可用于安全研究、技术调查与日常自动化。以权限模式控制执行、可审查变更提案；通过 /login 接入订阅服务、API 提供商或本地模型服务器，/model 选择模型。单二进制分发，亦支持 npm、Docker 容器与源码构建，可经 subagents、skills、hooks、MCP 扩展。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端内运行的 AI 编码代理，读取/编辑/运行/验证代码
- 接入订阅、API key 或本地模型（Ollama、LM Studio、OpenAI 兼容服务）
- 可扩展 subagents、skills、hooks 与 MCP servers
- 提供 Kali Linux 容器镜像用于安全研究场景

## 适用场景

- 让代理定位并修复失败的测试并运行相关测试
- 审查仓库安全漏洞并追踪到代码位置
- 梳理项目中的认证与访问控制逻辑
- 编写自动化脚本处理日志并标记重复错误

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L37: Alter Zero is an open-source AI coding agent written in Rust, inspired by Claude Code and Codex CLI. It works direc
> L43: |**Your choice of model**|Connect with a supported subscription or API key, run local models with Ollama or LM Stud

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/alter-zero 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 181 --> 214
    line [183, 184, 185, 186, 185, 187, 188, 189, 190, 191, 193, 196, 203, 204, 207, 212]
```

2026-11-26 183 → 2026-12-25 212（+29）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `0897d46da332` · [字段定义](../../DATASET.md)*
