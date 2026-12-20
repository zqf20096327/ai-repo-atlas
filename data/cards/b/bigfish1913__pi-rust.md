# bigfish1913/pi-rust

⭐ 427 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护 · 中文 README

**Rust 编写、面向开发者的 coding-agent 运行时与终端 CLI**

用 Rust 实现的 coding-agent 运行时与终端 Agent，始于对 Pi TypeScript SDK 的重实现。由 11 个可组合 crate 组成，覆盖 provider 适配器、可崩溃恢复的 agent 循环、运行时、终端 UI 与插件 ABI，同一实现可作为嵌入式 SDK、CLI 命令或全局加载的插件。会话以 JSONL 持久化，崩溃后从最后提交帧恢复；通过 models.json 配置 OpenAI 兼容网关，内置 faux 离线 provider 供无密钥测试。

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

- 11 个可组合 crate，同一实现可作 SDK、CLI 或插件
- JSONL 会话持久化，崩溃后从最后提交帧恢复
- models.json 配置 OpenAI/Anthropic 兼容网关与 compat 标志
- faux 离线 provider 支持无密钥无网络的确定性测试

## 适用场景

- 在终端用编码 agent 读取项目、修改代码并运行测试
- 在自己的 Rust 进程内嵌入 agent 循环
- 通过插件 SDK 为所有会话扩展工具与 provider
- 接入自定义 OpenAI 兼容网关使用自有模型

## 场景标签

`编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L20: stable plugin ABI — so the same code works as an embedded SDK or as a ready-to-run
> L283: Build an agent against a deterministic in-process provider — no API key, no

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 273 --> 441
    line [287, 294, 296, 298, 300, 303, 308, 313, 327, 333, 340, 347, 355, 356, 359, 361, 376, 383, 389, 394, 397, 406, 409, 422, 426, 427]
```

2026-11-21 287 → 2026-12-20 427（+140）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e57ee02e87a7` · [字段定义](../../DATASET.md)*
