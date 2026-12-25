# mpecan/tokf

⭐ 206 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mpecan/tokf) · [官网](https://tokf.net) · 个人维护

**压缩 CLI 命令输出的工具，降低 LLM 上下文消耗**

以 Rust 编写的 CLI 工具：拦截 git push、cargo test、docker build 等命令的冗长输出，按 TOML 过滤规则只保留关键行，README 声称减少 60–90% 上下文消耗。面向使用 AI 编码工具的开发者，通过安装 hook 让 AI agent 执行的每条命令自动过滤。内置 git/cargo/npm/docker/kubectl 等过滤器库，无专用过滤器时提供 err/test/summary 三个通用子命令；过滤规则为可编写、共享与覆盖的 TOML 文件，无需重编译，并提供过滤结果的可恢复原始输出（tokf raw）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TOML 配置驱动的命令输出过滤，无需重编译
- 内置 git/cargo/npm/docker/gradle/kubectl/pytest 等过滤器库
- tokf err/test/summary 三个通用命令处理任意输出
- tokf setup 自动检测 AI 工具并安装 hook，tokf gain 统计节省 token

## 适用场景

- 让 AI 编码 agent 执行命令时只看到精简输出，节省上下文窗口
- 查看 cargo test / git push 等命令时过滤编译与进度噪声
- 统计 AI 会话中命令输出的 token 节省量

## 场景标签

 · 领域:开发者工具/LLM 上下文优化

## 证据(README 行号)

> L8: **tokf.net** — reduce LLM context consumption from CLI commands by 60–90%.
> L10: Commands like `git push`, `cargo test`, and `docker build` produce verbose output packed with progress bars, compil
> L50: tokf setup                      # detect your AI tools and install hooks

## 星数曲线

```mermaid
xychart-beta
    title "mpecan/tokf 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-18", "2026-12-19", "2026-12-25"]
    y-axis "stars" 199 --> 207
    line [200, 201, 202, 203, 204, 205, 206, 206]
```

2026-11-26 200 → 2026-12-25 206（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `80a63b64d5e8` · [字段定义](../../DATASET.md)*
