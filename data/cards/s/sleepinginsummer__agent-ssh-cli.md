# sleepinginsummer/agent-ssh-cli

⭐ 91 · Rust · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/sleepinginsummer/agent-ssh-cli) · [官网](https://www.npmjs.com/package/agent-ssh-cli) · 个人维护 · 中文 README

**面向 AI Agent 的 CLI SSH 工具：远程执行/文件传输/黑白名单**

参考 classfang/ssh-mcp-server 能力设计改写的独立 CLI（Rust 发布为预编译平台包，运行需 Node.js/npm）。提供远端命令执行、上传（.part 临时文件、断点续传、失败重试）、下载、连接复用 daemon、命令白名单/黑名单（JS RegExp）、跳板机与 SOCKS5 代理、sudo/su 提权、known_hosts 指纹核对，以及仅监听 127.0.0.1 的浏览器可视化配置编辑器；凭据加密存于 secrets.json。通过导入 SKILL.md 供 Agent 调用，JSON 输出便于脚本与 AI 解析。目标用户是需要让 Agent 安全操作远端服务器的开发者与运维者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 把远程执行、上传/下载、连接复用封装为 Agent 可调用的本地命令
- 命令白/黑名单（JS RegExp）限制 Agent 可执行命令
- 上传/下载支持断点续传，exec 输出结构化 JSON 便于 AI 解析
- known_hosts 指纹核对与凭据加密存储（secrets.json/passwordRef）

## 适用场景

- 让 Claude Code/Codex 类 Agent 自动执行服务器运维命令
- 由 Agent 完成代码部署和 Docker 更新
- 在受命令黑白名单约束下授权 Agent 操作远端
- 用浏览器可视化编辑器管理多台 SSH 连接配置

## 场景标签

 · 领域:开发运维工具/Agent 工具链

## 证据(README 行号)

> L3: 基于 CLI 的 SSH 代理工具，按 ssh-mcp-server 的能力映射为 Agent 可调用的远端操作能力。
> L20: 本项目参考 classfang/ssh-mcp-server 的 SSH 操作能力设计，改写为独立 CLI 形式。感谢原项目提供的思路和能力基础。
> L32: - 通过命令黑白名单限制可执行命令

## 星数曲线

```mermaid
xychart-beta
    title "sleepinginsummer/agent-ssh-cli 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-12-18", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 89 --> 92
    line [90, 91, 90, 91, 91]
```

2026-11-26 90 → 2026-12-25 91（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `23932585d6cb` · [字段定义](../../DATASET.md)*
