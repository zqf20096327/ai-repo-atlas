# bigfish1913/pi-rust

⭐ 447 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/bigfish1913/pi-rust) · [官网](https://rpi.bigfisharc.cn/) · 个人维护 · 中文 README

**给开发者的 Rust 编码 agent 运行时与终端 CLI**

以 Rust 编写的 library-first 编码 agent 运行时，包含 11 个可组合 crate（provider 适配、可崩溃恢复的 agent 循环、运行时、终端 UI、稳定插件 ABI），同一实现可作为嵌入式 SDK 或 `rpi` 命令使用。项目最初是对 Mario Zechner 的 Pi TypeScript SDK 的 Rust 重实现，后加入自有插件 ABI。安装覆盖预编译二进制脚本、npm、crates.io、brew/scoop 与源码构建；会话以 JSONL 持久化并支持崩溃恢复，模型可通过 OpenAI/Anthropic 兼容网关配置。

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

- 11 个可组合 crate：provider 适配、可恢复 agent 循环、插件 ABI
- 同一代码可作为嵌入式 SDK、终端 CLI 与全局插件扩展
- 会话以 JSONL 持久化，崩溃后从最后提交帧恢复
- 支持 OpenAI/Anthropic 兼容网关与自定义 models.json 配置

## 适用场景

- 在终端中运行编码 agent 辅助读写代码
- 在自己进程内嵌入 agent（rpi-agent SDK）
- 开发工具或 provider 插件扩展每个会话
- 离线示例与 faux provider 做无网络的确定性测试

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L17: `rpi` is a library-first coding-agent runtime written in Rust, plus a terminal
> L18: agent built on top of it. Eleven composable crates span provider adapters, a
> L20: stable plugin ABI — so the same code works as an embedded SDK or as a ready-to-run

## 星数曲线

```mermaid
xychart-beta
    title "bigfish1913/pi-rust 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 284 --> 461
    line [298, 300, 303, 308, 313, 327, 333, 340, 347, 355, 356, 359, 361, 376, 383, 389, 394, 397, 406, 409, 422, 426, 427, 430, 432, 440, 447]
```

2026-11-25 298 → 2026-12-24 447（+149）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c61511bf5521` · [字段定义](../../DATASET.md)*
