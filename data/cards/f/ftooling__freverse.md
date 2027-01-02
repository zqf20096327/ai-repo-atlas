# ftooling/freverse

⭐ 10 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/ftooling/freverse) · [官网](https://ftooling.dev/freverse/) · 组织维护

**fcode 的二进制分析垂直插件包：只读沙箱 MCP 工具**

面向 fcode 的 Rust 编写二进制分析垂直包，由三部分组成：freverse-core 解析 ELF32/64、PE32/PE32+ 与 Mach-O 32/64，输出节区熵、导入导出符号、NX/PIE/RELRO 等安全缓解证据与字符串提取；freverse-mcp 提供十个带 schema 锁定的只读 MCP 工具；另有 fcode 插件包提供 /reverse 与 /decompile 模式及四个 UI 面板。SQLite 账本按 SHA-256 去重记录分析目标、笔记与假设。M0 仅限静态分析，动态执行被禁用，外部工具缺失时如实报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 Rust 解析 ELF/PE/Mach-O，核心检查无需外部运行时或 C 解析器
- 十个 schema 锁定的 MCP 工具，工作区路径限定且拒绝符号链接
- SQLite 证据账本按 SHA-256 去重并记录假设的置信度与状态
- 静态-only 安全边界：动态执行禁用、缺工具不伪造输出

## 适用场景

- 对自有或授权软件做静态分诊与符号检查
- 通过 fcode 的 /reverse /decompile 模式辅助逆向分析
- 检测 UPX/ASPack/Themida/VMProtect 等加壳嫌疑与熵异常节区
- 在 CTF 或恶意软件防御场景导出确定性 Markdown/JSON 报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L50: - **Native MCP server** (`freverse-mcp`): ten typed tools with a SHA-256
> L53: - **`fcode` plugin pack** (`plugin/fcode-plugin.toml`): `/reverse` and
> L3: `f*ckreverse`: static-first binary analysis, symbol inspection, and bounded

## 星数曲线

```mermaid
xychart-beta
    title "ftooling/freverse 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-27", "2027-01-02"]
    y-axis "stars" 9 --> 12
    line [11, 10, 10]
```

2026-12-26 11 → 2027-01-02 10（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `40a7d8ca87e0` · [字段定义](../../DATASET.md)*
