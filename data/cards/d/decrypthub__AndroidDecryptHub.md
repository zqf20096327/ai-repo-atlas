# decrypthub/AndroidDecryptHub

⭐ 302 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/decrypthub/AndroidDecryptHub) · [官网](https://decrypthub.com/) · 组织维护 · 中文 README

**面向 AI Agent 的 Android 运行时分析与 MCP 工具平台**

由两部分组成：手机端通过 Zygisk 向目标 App 注入轻量 Agent，电脑端 Host Daemon 提供存储、反汇编、索引与 100 项 MCP 工具，CLI `adh` 将其接入 Claude Code、Codex、Cursor 等 AI 客户端。能力覆盖 Java/JNI/Native Hook、加密与 TLS 明文观察、内存读写、DEX 脱壳、Capstone 反汇编、perf/eBPF 硬件观察点及 VMP 静态分析与 Unicorn 仿真。要求已 root 且开启 Zygisk 的 arm64-v8a 手机，手机模块与电脑端需同版本配套升级，仅限授权与可信网络环境使用。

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

- 100 项 MCP 工具，`--focused` 模式暴露 28 个高频核心工具
- Java/`RegisterNatives`/Native `got`/`inline`/`vtable` 等多层 Hook
- perf/eBPF uprobe 硬件观察点免 ptrace 监控，可选 QBDI 指令追踪
- PC 侧内置 Unicorn ARM64 混合仿真与 vmp_* 静态分析工具

## 适用场景

- 让 AI 客户端调用 MCP 工具定位 App 中签名参数（如 X-Sign）的生成位置
- 对目标 Android 应用做加密函数与 TLS 明文的运行时观察与证据核验
- 对加固/VMP 保护代码进行静态反汇编与 Unicorn 仿真验证

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 **AI Agent** 的 Android 运行时分析平台。手机端通过 Zygisk 注入轻量 Agent，电脑端 Host Daemon 提供存储、反汇编、索引与 **100 项 MCP 工具**，通过 `adh` 接入
> L56: 推荐开启 **`--focused`**（暴露 28 个高频核心工具 + `adh_find_tools` 按需检索，避免一次性塞进 100 个 schema）：

## 星数曲线

```mermaid
xychart-beta
    title "decrypthub/AndroidDecryptHub 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 134 --> 317
    line [149, 302]
```

2026-12-28 149 → 2026-12-31 302（+153）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `429a5518115e` · [字段定义](../../DATASET.md)*
