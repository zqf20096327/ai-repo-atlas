# LING71671/open-reverselab

⭐ 1,418 · Python · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/LING71671/open-reverselab) · [官网](https://ling71671.github.io/open-reverselab/) · 个人维护 · 中文 README

**面向逆向工程人员的 AI 分析工作台，覆盖红/蓝双视角**

提供桌面端工作区，用户指定文件、目录或 URL 目标与 Goal，由配置的 OpenAI 兼容端点驱动任务执行，画布展示执行分支并保留日志与报告等证据。支持 red/blue/both 三种分析策略、无数量限制的并发 Goal、工作区隔离。内置安全知识库（Web/CTF、Android/APK、Windows/PE 等）经 kb 子模块引入，通过 MCP 连接 Ghidra、Frida、x64dbg、Rizin 等外部工具。桌面包仅限 Windows x64，macOS/Linux 走 CLI/MCP 源码流程；Python 3.11+ 与 MCP 服务器需单独安装配置。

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

- red/blue/both 独立分析策略，both 模式下交换证据并独立校验
- 并发 Goal 无应用层数量限制，可运行中追加指令或停止
- 知识库经 Git 子模块与 Extensions 页导入，支持 MCP stdio 与 Streamable HTTP
- MCP 工具对接 Ghidra、Frida、x64dbg、Rizin

## 适用场景

- 对二进制样本或 APK 做红队/蓝队视角的 AI 辅助分析
- CTF 题目解包、密码题求解与 Web 探测
- 整理恶意软件分析工作流并留存执行证据

## 场景标签

`工作流自动化` `网络安全` · 领域:效率与自动化

## 证据(README 行号)

> L3: Open ReverseLab — AI reverse engineering workspace
> L37: 3. Open Settings and configure an OpenAI-compatible chat-completions endpoint and model, then enter a target and ob
> L49: The knowledge base covers Web/CTF, Android/APK, Windows/PE, and general topics such as cryptography and protocols. 

## 星数曲线

```mermaid
xychart-beta
    title "LING71671/open-reverselab 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1288 --> 1429
    line [1299, 1352, 1358, 1364, 1368, 1370, 1372, 1370, 1374, 1376, 1379, 1382, 1385, 1386, 1388, 1391, 1397, 1401, 1405, 1406, 1408, 1413, 1416, 1418, 1418]
```

2026-11-07 1,299 → 2026-12-07 1,418（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 mid · 依据 README sha `3c3cbe3d020b` · [字段定义](../../DATASET.md)*
