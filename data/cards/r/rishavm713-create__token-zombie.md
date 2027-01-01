# rishavm713-create/token-zombie

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/rishavm713-create/token-zombie) · [官网](https://rishavm713-create.github.io/token-zombie/) · 个人维护

**Claude Code 本地插件：裁剪工具输出、成本预警与会话交接以省 token**

以 Claude Code 插件形式分发的本地工具，通过 hooks 在每次工具调用后裁剪长日志等噪声输出，把完整原文保存在本机供 tz recall 逐字节取回；在对话变大或 prompt cache 将冷时发出预警；写交接便签让新会话继续任务；内置 pre-tool 检查破坏性命令与密钥文件读取（自述为 best-effort 而非安全边界）。核心裁剪不调用模型、不发送遥测。需 Claude Code 与 Python 3.8+，Windows 另需 Git for Windows，一条命令安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hook 自动裁剪长输出并在本地保存完整原文，tz recall 可逐字节取回
- 对话体量与 prompt cache 失效预警，状态栏显示 token 使用/节省
- 交接便签（done/left/next）支持跨会话任务续接
- 内置短回复/精简代码等规则集（core rules、tz-lean-rules 等）

## 适用场景

- Claude Code 长会话中反复重发长日志导致费用攀升时裁剪输出
- 新开聊天不想重新解释任务背景时交接上下文
- 在执行破坏性命令或读取 .env/SSH 密钥前获得提示
- 按项目文件检索代码与笔记而不整读文件进对话

## 场景标签

`Agent 记忆` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: A free, local Claude Code plugin that saves tokens: it trims noisy output and keeps the full text,
> L61: - **Hook**: a small step Claude Code runs before or after a tool, which is how TOKEN ZOMBIE trims output.
> L144:     A[Claude runs a tool] --> B{TOKEN ZOMBIE hook}

## 星数曲线

```mermaid
xychart-beta
    title "rishavm713-create/token-zombie 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `192d50af35e1` · [字段定义](../../DATASET.md)*
