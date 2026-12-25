# spences10/nopeek

⭐ 20 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/spences10/nopeek) · 个人维护

**让 LLM 编码会话按需读取密钥的 CLI，减少意外泄露**

面向使用 LLM 编码代理的开发者的 CLI 工具：从 .env/.tfvars/.tfvars.json 等密钥文件解析选定的密钥，直接注入单个子进程环境运行命令，避免代理为跑一条命令而读取或打印整个密钥文件。全程不打印值、不生成临时文件、不留第二副本，无需守护进程或密钥存储。附带 audit（递归扫描密钥文件与 Git 跟踪状态）和 init（审计云 CLI 认证方式）两条咨询性命令。明确声明不防护子进程主动泄露或被污染会话等场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- run 命令将选定密钥直接传入子进程环境，不生成临时文件或 shell 输出
- fail-closed 严格语法解析 .env/.tfvars/.tfvars.json，畸形输入不打印值即失败
- audit 递归扫描密钥文件并分类 Git 跟踪状态，不输出匹配值
- 无需守护进程、账号、密钥存储、会话钩子或代理检测

## 适用场景

- 让编码代理运行需 API key 的脚本时不必读取整个 .env
- 扫描仓库中密钥文件的暴露面与 Git 忽略覆盖情况
- 审计 aws/gcloud/az 等云 CLI 是否应迁移到原生认证配置

## 场景标签

 · 领域:开发者工具/安全

## 证据(README 行号)

> L6: CLI for reducing accidental secret disclosure in LLM coding sessions.
> L13: Tell your coding agent:
> L16: > `pnpx nopeek run .env --only KEY -- your-command`. Do not read or

## 星数曲线

```mermaid
xychart-beta
    title "spences10/nopeek 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-26 20 → 2026-12-25 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4a3568caaf21` · [字段定义](../../DATASET.md)*
