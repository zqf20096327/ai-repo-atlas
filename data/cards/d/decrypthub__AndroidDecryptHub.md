# decrypthub/AndroidDecryptHub

⭐ 313 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/decrypthub/AndroidDecryptHub) · [官网](https://decrypthub.com/) · 组织维护 · 中文 README

**面向 AI Agent 的 Android 运行时分析与逆向平台**

由手机端与电脑端两部分组成：手机端通过 Zygisk 模块（KernelSU/Magisk 刷入，仅 arm64-v8a）注入轻量 Agent；电脑端 Host Daemon 提供存储、反汇编、索引与 100 项 MCP 工具，CLI 通过 pip 安装并经 `adh` 接入 MCP 客户端。能力覆盖加密与 TLS 明文观察、Java/JNI/Native Hook、内存读写与 DEX 脱壳、SO 重建、Capstone 反汇编、Unicorn ARM64 仿真等。README 要求仅限授权与可信局域网使用。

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

- 手机 Zygisk 注入 + 电脑 Host 提供 100 项 MCP 工具
- 支持 Java/JNI/Native Hook 与 TLS/加密 API 明文观察
- 内置 Unicorn ARM64 仿真与 9 项 VMP 分析工具
- 支持 `--focused` 模式暴露 28 个高频核心工具按需检索

## 适用场景

- 分析目标 App 中加密签名（如 X-Sign）的生成位置
- 对加固 App 做内存脱壳与 SO 重建
- 通过 AI Agent 对话式驱动运行时分析工作流

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 **AI Agent** 的 Android 运行时分析平台。手机端通过 Zygisk 注入轻量 Agent，电脑端 Host Daemon 提供存储、反汇编、索引与 **100 项 MCP 工具**，通过 `adh` 接入
> L56: 推荐开启 **`--focused`**（暴露 28 个高频核心工具 + `adh_find_tools` 按需检索，避免一次性塞进 100 个 schema）：

## 星数曲线

```mermaid
xychart-beta
    title "decrypthub/AndroidDecryptHub 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 133 --> 325
    line [149, 302, 309, 309]
```

2026-12-28 149 → 2027-01-02 309（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `2a0e9f2050a3` · [字段定义](../../DATASET.md)*
