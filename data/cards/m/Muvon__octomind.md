# Muvon/octomind

⭐ 686 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/Muvon/octomind) · [官网](https://octomind.run) · 组织维护

**面向终端与 CI 的开源终端编码 Agent，强调降低 token 消耗**

以 Rust 编写的开源（Apache 2.0）编码 Agent：读取与编辑代码、运行命令与测试，支持交互式 CLI、非交互 CI 脚本、daemon、WebSocket 服务器与 ACP 编辑器集成五种运行方式。关键机制包括上下文压缩（旧消息替换为摘要且可原样召回）、TOML 文件定义的 guards/hooks/validators 规则层，以及默认搭载的闭源免费插件 Besydr，负责完成度检查与经验学习。模型来源可选付费 hub、多家 API 提供商、ChatGPT 登录或本地模型服务；默认不询问即执行命令，沙箱依赖 Linux Landlock 内核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 上下文压缩与 recall 工具：摘要替换旧消息且保持 prompt 缓存有效
- guardrails.toml 定义 guards/hooks/validators，无模型参与判定，可复用于 CI 与 daemon
- Besydr 插件在循环五个事件点介入：注入经验、拒绝冲突调用、检查完成度等
- 五种运行面：CLI、非交互 --format、daemon、WebSocket、ACP（Zed/JetBrains/VS Code/Neovim）

## 适用场景

- 在终端会话中让 Agent 直接读取代码、修 bug 并运行测试
- 在 CI 或定时任务中以 --format jsonl 非交互运行编码任务
- 在 Zed/JetBrains/VS Code 等 ACP 编辑器中内嵌 Agent
- 通过 TOML 规则阻止危险命令（如 rm -rf）并在 Agent 结束后自动校验

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L26: Octomind reads and edits your code and runs commands and tests, in your terminal or in CI. On the same model, gpt-6
> L77: You're now in a session with the `developer` agent. Type what you want done. It reads your code and runs commands w
> L146: |Surface|Use it for|Docs|

## 星数曲线

```mermaid
xychart-beta
    title "Muvon/octomind 星数(近 19 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 656 --> 687
    line [658, 660, 663, 662, 666, 669, 670, 669, 668, 673, 675, 673, 676, 677, 679, 681, 682, 685, 685]
```

2026-12-04 658 → 2027-01-02 685（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `03c4daec8464` · [字段定义](../../DATASET.md)*
