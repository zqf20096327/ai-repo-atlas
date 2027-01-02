# nixnado/wherein

⭐ 6 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/nixnado/wherein) · [官网](https://nixnado.dev/posts/wherein/) · 个人维护

**为编码 agent 定位提示相关文件并构建预算内上下文的 Rust CLI**

wherein 是 Rust CLI 与库，无需索引或后台服务，在本地分析 Git 仓库的文件路径、定义、文本匹配与文件间链接，对自然语言问题给出排序后的文件建议。提供两种模式：给 agent 输出紧凑项目地图与建议文件，或为无法打开文件的模型构建受限预算的提示（默认 4 KiB 地图 + 10 KiB 文件内容）。包含凭据文件跳过、控制序列清除与密钥脱敏等安全机制，支持 stdio 服务与内存索引复用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需索引/后台服务，本地运行，包含未提交编辑与未忽略新文件
- 预算化上下文构建：弱匹配文件自动少分配 token
- 密钥脱敏与凭据文件跳过，Unix 下拒绝符号链接
- serve --stdio 与 Workspace 复用内存索引，适配重复查询

## 适用场景

- 为编码 agent 提供回答问题应查看哪些文件的起点
- 为无法自行打开文件的模型准备预算受限的提示上下文
- 在发送给模型前对仓库内容做密钥脱敏

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Find the files that answer a question about a Git repository. `wherein` is a Rust CLI and
> L4: library that gives a coding agent a ranked starting point or builds a size-limited prompt
> L26: |Give an agent a starting point|`wherein --agent "How does secret redaction work?"`|A compact project map and sugge

## 星数曲线

```mermaid
xychart-beta
    title "nixnado/wherein 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2027-01-01 6 → 2027-01-02 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `08077ee5fc21` · [字段定义](../../DATASET.md)*
