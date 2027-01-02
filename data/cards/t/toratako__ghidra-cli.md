# toratako/ghidra-cli

⭐ 18 · Rust · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/toratako/ghidra-cli) · 个人维护

**为 AI agent 自动化 Ghidra 逆向工程的 Rust CLI**

Rust 编写的命令行工具，让 AI agent 调用 Ghidra 完成原生二进制逆向：支持反编译、查询、类型操作、脚本执行与补丁。每项目维持一个持久 Java 桥接，使分析状态在多条命令间保留于 Ghidra 的 JVM 中。需安装 Ghidra 12.1+ 与完整 JDK，可通过 cargo 从源码安装或下载 Windows/Linux/macOS 预编译二进制，附带供 Claude Code 等编程型 agent 安装的技能包（仅含命令用法示例）。项目声明处于活跃开发期，不考虑任何向后兼容。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- headless 反编译、查询、类型、脚本与补丁操作，输出结构化 JSON
- 每项目一个持久 Java 桥接，跨命令保留 Ghidra JVM 分析状态
- 提供供 agent 安装的技能 ZIP，可用 GitHub Artifact Attestations 校验
- 预编译二进制覆盖 Windows/Linux/macOS

## 适用场景

- 让 AI agent 自动执行二进制反编译与分析
- CTF 逆向场景中由 agent 批量查询与补丁
- 在 ChatGPT Web 沙箱中上传工具与技能进行无头分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: A Rust CLI for AI agents automating native-binary reverse engineering with
> L41: There is already an optimized ghidra-cli skill for strong agents.
> L46: Install ghidra-cli skill (If you download from releases, use `ghidra-cli-<version>-skill.zip`) to your agents:

## 星数曲线

```mermaid
xychart-beta
    title "toratako/ghidra-cli 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-19", "2026-12-27", "2027-01-02"]
    y-axis "stars" 16 --> 19
    line [18, 17, 18, 18]
```

2026-12-04 18 → 2027-01-02 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `78784738304e` · [字段定义](../../DATASET.md)*
