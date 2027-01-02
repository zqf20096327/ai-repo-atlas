# sleepinginsummer/agent-ssh-cli

⭐ 94 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/sleepinginsummer/agent-ssh-cli) · [官网](https://www.npmjs.com/package/agent-ssh-cli) · 个人维护 · 中文 README

**给 AI Agent 调用 SSH 的本地 CLI：远程执行、传文件、命令黑白名单**

用 Rust 编写的本地 SSH CLI，将远程命令执行、文件上传下载（.part 断点续传）、SSH 长连接复用（后台 daemon 连接池）与命令黑白名单封装为 Agent Skill 可调用的本地命令。参数顺序不受限制，密码加密存入独立 secrets.json，连接前核对 known_hosts 指纹。配置通过本地浏览器可视化 UI 表单化编辑（仅监听 127.0.0.1），需 Node.js >= 18、npm >= 8，支持 Windows/macOS/Linux 预编译包。参考 classfang/ssh-mcp-server 的设计思路改写。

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

- 后台 daemon 常驻复用 SSH 长连接，免重复握手
- 命令黑白名单与 Bash 语法位置检查、SFTP 只读脚本复核
- 上传/下载支持 .part 断点续传与目录递归
- 本地可视化配置 UI，一键测连接与指纹确认

## 适用场景

- 让 AI Agent 连服务器查日志、重启服务、部署代码
- 通过 AI 批量传文件或拉取线上日志
- 按服务器粒度配置命令黑白名单后安全交权给 AI
- 修改 Nginx 配置、签证书等远端运维操作

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: 给 AI 用的本地 SSH 运维工具：自带可视化配置网页、Rust 原生极速执行、SSH 长连接复用、断点续传和严格的命令黑白名单。
> L23: `agent-ssh-cli` 参考 classfang/ssh-mcp-server 的设计思路，用 Rust 改写成了独立的本地 CLI，专门给 AI Agent 安全、快速地操作远端服务器。

## 星数曲线

```mermaid
xychart-beta
    title "sleepinginsummer/agent-ssh-cli 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 89 --> 95
    line [90, 91, 90, 91, 92, 94, 94]
```

2026-12-03 90 → 2027-01-02 94（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `90eeb89d67b2` · [字段定义](../../DATASET.md)*
