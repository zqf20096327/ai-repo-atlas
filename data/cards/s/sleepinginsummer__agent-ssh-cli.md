# sleepinginsummer/agent-ssh-cli

⭐ 94 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/sleepinginsummer/agent-ssh-cli) · [官网](https://www.npmjs.com/package/agent-ssh-cli) · 个人维护 · 中文 README

**给 AI Agent 调用的本地 SSH 运维 CLI：远程执行/传输/黑白名单**

参考 classfang/ssh-mcp-server 设计思路、用 Rust 改写的独立 CLI，把远程执行、文件上传下载（断点续传）、SSH 长连接复用（后台 daemon 连接池）和命令黑白名单封装为 Agent 可调用的本地命令。具名参数顺序不限以提升 AI 工具调用成功率；通过 SKILL.md 供 agent 接入，配套本地可视化配置网页（仅监听 127.0.0.1）管理服务器、跳板机、密钥与黑白名单，密码加密存入 secrets.json。需 Node.js/npm 环境，MIT-NC-1.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 原生二进制 + daemon 常驻复用 SSH 长连接，第二条命令起免重复握手
- 上传/下载支持 .part 临时文件与断点续传
- 命令黑白名单、known_hosts 指纹核对、密码加密存储的安全边界
- 本地可视化配置网页，表单化管理服务器/分组/跳板机/黑白名单

## 适用场景

- 让 AI Agent 帮我查日志、看进程、重启服务、部署代码和 Docker
- 通过 AI 批量传文件、改 Nginx、签证书并拉取线上日志
- 按服务器粒度配置命令黑白名单，只放行放心操作后交权给 AI
- 一键测连接和确认指纹后把服务器配置交给 agentsshcli 管理

## 场景标签

 · 领域:AI Agent 基础设施/远程运维

## 证据(README 行号)

> L23: `agent-ssh-cli` 参考 classfang/ssh-mcp-server 的设计思路，用 Rust 改写成了独立的本地 CLI，专门给 AI Agent 安全、快速地操作远端服务器。
> L31: |**AI 工具调用成功率**|底层解析器已**解除具名参数顺序限制**（`--json`、`--timeout`、`--no-cache` 放子命令前或后都行），配合精简 Skill，双模型（DeepSeek + Qwen4）首

## 星数曲线

```mermaid
xychart-beta
    title "sleepinginsummer/agent-ssh-cli 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 89 --> 95
    line [90, 91, 90, 91, 92, 94]
```

2026-12-02 90 → 2027-01-01 94（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5f9abe528e47` · [字段定义](../../DATASET.md)*
