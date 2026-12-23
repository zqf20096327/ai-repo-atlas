# izzzzzi/agent-assh

⭐ 23 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/izzzzzi/agent-assh) · 个人维护

**让 LLM agent 通过 SSH 执行命令并按需读取输出的 CLI**

Go 编写的 CLI 工具，供 AI agent 在远程服务器上通过 SSH 执行命令：以 JSON 返回退出码与 output_id，agent 再按 ID 分页读取输出片段（默认 50 行），避免读取全部输出。支持 tmux 持久会话、后台任务（exec-async/job-status）、多主机 fleet 执行、文件读取（transfer）、会话生命周期管理（TTL、gc、导出），并提供只读/ops 等命令权限配置、危险命令拦截分类器与审计。通过 skills 目录接入 Codex 与 Claude Code。需要 Node.js 18+（npm 安装）、OpenSSH 客户端；单次命令不走 tmux，SSH 输出缓冲上限 32 MiB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 命令输出按 output_id 分页读取，v1.5.0 读取 32 MiB 文件中部 50 行的时间与峰值内存显著低于 v1.4.0（README 含基准数据）
- tmux 持久会话：cd/export 状态跨调用保留，支持后台任务与 job-status 轮询
- 提供 Codex 与 Claude Code 的 SKILL.md 技能目录及 assh prompt 说明输出
- 安全机制：命令权限 profile、危险命令分类器拦截、--host-key-policy、命令哈希审计

## 适用场景

- 让 agent 在测试服务器上执行远程命令并只读取需要的输出行
- 通过持久会话让 agent 分步操作服务器并保留工作目录状态
- agent 并行管理多台主机的命令执行（fleet exec）
- 限制 agent 可执行命令范围（readonly profile、safety.rules）

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L10: `assh` помогает ИИ-агенту выполнять команды по SSH и читать только нужные строки вывода. Агент проверяет код заверш
> L72: CLI выполняет команды, а навык объясняет агенту, как выбрать команду и проверить результат. Скопируйте весь каталог

## 星数曲线

```mermaid
xychart-beta
    title "izzzzzi/agent-assh 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-18", "2026-12-23"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-24 22 → 2026-12-23 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `03ff15c03ca7` · [字段定义](../../DATASET.md)*
