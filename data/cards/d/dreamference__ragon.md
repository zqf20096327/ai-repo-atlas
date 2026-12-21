# dreamference/ragon

⭐ 42 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/dreamference/ragon) · 组织维护

**在自有硬件上完全本地运行的编码代理，兼容 Claude/OpenAI**

OpenAI Codex 的 fork，包含终端编码代理、聊天助手与桌面应用，全部运行在用户自有节点上，无云端依赖。节点端在 NVIDIA DGX Spark、Apple silicon Mac、AMD Ryzen AI Max 等设备上运行模型，客户端通过本地网络或远程访问层连接。提供 262K token 上下文、投机解码、KV cache 分页、每任务独立 git 分支的夜间队列任务，以及 `ragon-admin audit egress` 出网审计和 `/airgapped on` 网络隔离。许可证为 AGPL v3，无遥测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 终端编码代理 + 聊天助手 + 桌面应用 + VS Code 扩展，全部本地运行
- 出网审计命令 `ragon-admin audit egress` 与 `/airgapped on` 内核级网络隔离
- 262K token 上下文与投机解码、分页 KV cache、写时复制 fork
- 支持 DGX Spark、Apple silicon Mac、AMD Ryzen AI Max 多平台节点

## 适用场景

- 在不允许代码上云的环境（客户项目/受监管数据）使用编码代理
- 在自有 DGX Spark 或桌面硬件上替代云端 coding agent
- 通过夜间队列让代理在独立 git 分支上过夜处理任务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L1: Ragon is an OpenAI Codex fork that runs entirely on a desk-side NVIDIA DGX Spark (or a compatible machine), with no 
> L7: **A fully local alternative to cloud coding agents.** A coding agent, a chat assistant and a desktop
> L177: |**`ragon`, the terminal agent**|Reads your repository, runs commands and tests, edits code, and asks before anyth

## 星数曲线

```mermaid
xychart-beta
    title "dreamference/ragon 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-27", "2026-12-03", "2026-12-10", "2026-12-21"]
    y-axis "stars" 0 --> 45
    line [3, 4, 41, 42, 42]
```

2026-11-22 3 → 2026-12-21 42（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `5de437d88f15` · [字段定义](../../DATASET.md)*
