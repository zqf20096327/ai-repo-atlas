# LING71671/open-reverselab

⭐ 1,442 · Python · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/LING71671/open-reverselab) · [官网](https://ling71671.github.io/open-reverselab/) · 个人维护 · 中文 README

**AI 逆向工程工作区：桌面应用编排红/蓝分析与 MCP 工具**

面向目标驱动逆向工程的开源工作区，提供 Windows 桌面应用与 CLI/MCP 两条使用路径。桌面端支持 red/blue/both 三种分析策略（独立策略、执行中交换证据）、无应用层限制的并发 Goals、运行中追加指令与停止控制，以及活动/日志/报告视图留存证据。知识库经 `kb` Git 子模块引入，覆盖 Web/CTF、Android/APK、Windows/PE 与密码学等主题；MCP 支持 stdio 与 Streamable HTTP，工具适配 Ghidra、Frida、x64dbg、Rizin。桌面包不含知识库与 MCP 服务器，需通过 Extensions 单独安装；模型端点由用户自行配置。作者声明将暂停维护一段时间。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- red/blue/both 独立策略与并发 Goals，运行中可追加指令或停止
- MCP 工具接入 Ghidra、Frida、x64dbg、Rizin，支持 stdio 与 Streamable HTTP
- 知识库覆盖 Web/CTF、Android/APK、Windows/PE 与密码学主题，经 Git 子模块分发
- Windows x64 安装包与便携 ZIP，SHA256 校验可在无模型时本地运行

## 适用场景

- 对文件、目录或 URL 目标执行红/蓝双向逆向分析
- CTF 解题中检索配套知识并调用工具链
- 接入已装好的 Ghidra/Frida/x64dbg 作为 AI 可调用工具
- 在源码工作区中让外部 AI 客户端按 boards 任务路由执行分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: Open ReverseLab — AI reverse engineering workspace
> L29: Select `red / blue / both` in the upper-left corner, choose a workspace, and enter a file, directory, or URL target
> L45: 3. Open Settings and configure an OpenAI-compatible chat-completions endpoint and model, then enter a target and ob

## 星数曲线

```mermaid
xychart-beta
    title "LING71671/open-reverselab 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-23"]
    y-axis "stars" 1381 --> 1447
    line [1386, 1388, 1391, 1397, 1401, 1405, 1406, 1408, 1413, 1416, 1418, 1420, 1422, 1425, 1429, 1431, 1434, 1433, 1439, 1441, 1442, 1442]
```

2026-11-24 1,386 → 2026-12-23 1,442（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `a50f10ac1353` · [字段定义](../../DATASET.md)*
