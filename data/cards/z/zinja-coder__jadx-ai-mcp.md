# zinja-coder/jadx-ai-mcp

⭐ 3,092 · Java · Apache-2.0 · 推送 2026-12-01 · [GitHub](https://github.com/zinja-coder/jadx-ai-mcp) · 个人维护

**让 LLM 通过 MCP 实时分析 JADX 反编译代码的插件与服务器**

由两部分组成：JADX 反编译器的插件与独立的 Python MCP 服务器，二者经 HTTP 通信，使 Claude Desktop、Cherry Studio、LM Studio 等 LLM 客户端可实时读取反编译的 Android 应用上下文。提供 30 余个 MCP 工具，覆盖类/方法/字段源码读取、关键字搜索、smali 获取、Manifest 与资源读取、重命名、注释写入、xrefs 交叉引用及调试器栈帧/线程/变量查询，支持 stdio 与 HTTP 两种传输模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30+ 个 MCP 工具：类/方法源码、smali、Manifest、资源、xrefs、重命名与注释
- 支持 stdio 与 HTTP Stream 双传输模式，可配置双端 host/port
- 支持 Claude Desktop、Cherry Studio、LM Studio 等 LLM 客户端接入
- 可通过 uv tool install 安装为可执行命令

## 适用场景

- APK 逆向分析时让 LLM 解释当前选中的类与方法
- 检测反编译代码中的硬编码密钥与不安全 API 用法
- 借助 AI 对混淆代码批量重命名并生成注释
- 调试 APK 时把调试器栈帧/变量交给 LLM 分析执行流

## 场景标签

`网络安全` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L190: **JADX-AI-MCP** is a plugin for the JADX decompiler that integrates directly with Model Context Protocol (MCP) to 
> L235: **JADX MCP Server** is a standalone Python server that interacts with a `JADX-AI-MCP` plugin (see: jadx-ai-mcp) vi

## 星数曲线

```mermaid
xychart-beta
    title "zinja-coder/jadx-ai-mcp 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 2918 --> 3107
    line [2933, 2995, 3008, 3007, 3008, 3007, 3009, 3011, 3014, 3017, 3021, 3022, 3023, 3025, 3030, 3037, 3040, 3041, 3044, 3051, 3070, 3076, 3086, 3087, 3092]
```

2026-11-07 2,933 → 2026-12-07 3,092（+159）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `60fab524eaf6` · [字段定义](../../DATASET.md)*
