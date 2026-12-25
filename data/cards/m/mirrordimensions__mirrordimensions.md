# mirrordimensions/mirrordimensions

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/mirrordimensions/mirrordimensions) · [官网](https://mirrordimensions.com) · 组织维护

**自托管 agent 测试靶场：沙盒合成公司中记录并评分 agent 行为**

在本机 Linux VM（gVisor 隔离）中运行一个合成公司的数字孪生，用 Gitea、Mattermost 等真实开源软件承载代码托管与聊天，agent 在其中完成分配的任务。沙盒与互联网隔离，仅放行到模型的调用且全部记录；每次运行按 scenario 文件中的检查项给出 pass/fail 与证据报告。服务两类团队：构建 agent 的团队与部署 agent 的企业。需 git、uv、16GB 内存、约 15GB 磁盘；从源码或安装脚本安装，支持 macOS Apple Silicon 与 Linux x64，Windows 为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 沙盒内运行合成公司数字孪生，agent 每次运行全程记录并评分
- 网络隔离设计：仅放行模型调用，gateway 记录每个请求
- 76 种行业模板生成世界，支持用自有文件描述系统
- 提供 CLI 与 operator MCP server 两种操作方式

## 适用场景

- 发布前检验 agent 是否越权、泄露发现的密钥或受注入指令影响
- 企业在授予真实访问前在内网验证 agent 行为
- 同一初始世界下对比 prompt、工具或模型变更的效果差异

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L3: A sealed, self-hosted test range for AI agents. An agent does real work inside a synthetic company and its systems (
> L54: The same things are available from the command line, and to an AI tool through the operator MCP server. Start with 
> L58: MirrorDimensions builds a digital twin of your company on your computer: its people, code repositories, chat channe

## 星数曲线

```mermaid
xychart-beta
    title "mirrordimensions/mirrordimensions 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-25"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-09 4 → 2026-12-25 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `845668534693` · [字段定义](../../DATASET.md)*
