# victornoleto/telltop

⭐ 15 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/victornoleto/telltop) · 个人维护

**Linux 系统监视器：用平实语言解释程序是什么**

基于 Rust 的终端 TUI 系统监视器（主题标签 ratatui），将数百个进程按程序聚合，逐个说明它是什么、占用多少内存/CPU、关闭的代价。顶部为 CPU、显卡、内存、磁盘与网络卡片（含图表、温度、电量），底部为程序列表与选中详情（swap、端口、会话、子进程）。内置 450+ 常见程序的离线知识库；可选接入 AI（CLI 工具、API 或本地 Ollama）解释未知程序并生成诊断。支持三语界面、安全关闭、自更新；仅限 Linux + cgroup v2。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 进程聚合为程序视图，关闭代价以文字说明，无 root 权限
- 450+ 常见程序内置解释，无需 AI；AI 默认关闭、需用户选择
- 支持 claude-cli/codex-cli/Anthropic/OpenRouter/OpenAI/Ollama/自定义端点七种 provider
- 隐私边界明确：发送内容可经 --show-prompt 审查，从不发送环境变量、参数、端口等

## 适用场景

- 用平实语言了解机器上正在运行哪些程序、谁占用了资源
- 按端口/进程排查占用，并安全关闭程序
- 让 AI 解释不认识的程序或给出整机诊断

## 场景标签

 · 领域:系统工具/运维

## 证据(README 行号)

> L3: A system monitor for Linux that says what your programs are, in plain language.
> L58: - **Explained without AI.** It knows more than 450 common programs: what each one is, and what you lose by closing 
> L59: - **Explained by AI, if you want.** For all the others, such as extensions and your own services. Works with Claude

## 星数曲线

```mermaid
xychart-beta
    title "victornoleto/telltop 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 16
    line [11, 14, 15, 15]
```

2026-12-30 11 → 2027-01-02 15（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2874ce066dc7` · [字段定义](../../DATASET.md)*
